## Setup with Docker containers

Using Elasticsearch with TLS enabled requires having certificates and keys in all the nodes, both for "http" (external requests, on port 9200) and "transport" (internal communication, on port 9300). Those certificates and keys may be generated externally, copied to the appropriate locations and being pointed to in some configuration variables. 

Here, a method for generating them using the Elasticsearch tools, and installing them in two nodes, is described. This is only one of the possible options. We'll be using .p12 stores without password, since it cannot be configured in a file (or environment variable), which complicates the Docker installation. We'll be always using the default file names and location. Certificate files must be placed in the Elasticsearch `config` directory.

We'll first launch an instrumental Elasticsearch container, just for certificate generation

```
# Instrumental container for creating the certificates
docker run -d --name elastic-cert \
    -e "ELASTIC_PASSWORD=elastic123" \
    -d docker.elastic.co/elasticsearch/elasticsearch:8.15.1
```

Then, we generate the root CA key and certificate, stored in a `p12` file. We could include the `--pem` option to generate individual files (not done here). Password should be set to empty. This will be used for the SSL certificates generation and may also be used in clients as needed.
```
docker exec -it elastic-cert /usr/share/elasticsearch/bin/elasticsearch-certutil ca
```

Generate certificates for the transport (between nodes), also as a single `p12` file that will be the same for all nodes.
```
docker exec -it elastic-cert /usr/share/elasticsearch/bin/elasticsearch-certutil cert
```

Now, we generate the certificates for each instance, following the interactive session. One certificate/key set should be generated for each node

```
docker exec -it elastic-cert /usr/share/elasticsearch/bin/elasticsearch-certutil http
```

The generated material can be dowloaded like this

```
docker cp elastic-cert:/usr/share/elasticsearch/elastic-stack-ca.p12 .
docker cp elastic-cert:/usr/share/elasticsearch/elastic-certificates.p12 .
# One directory per node will be created
docker cp elastic-cert:/usr/share/elasticsearch/elasticsearch-ssl-http.zip . && unzip elasticsearch-ssl-http.zip
```

Create the $HOME/elasticsearch-data to store the data, so that it can be recovered in case of container failure.

The following command shows how to launch a container

```
# Master node
docker run --name elastic8-db --network host \
    -e "discovery.type=multi-node" \
    -e "discovery.seed_hosts=192.168.122.8,192.168.122.9" \
    -e "cluster.initial_master_nodes=vm8" \
    -e "network.host=192.168.122.8" \
    -e "node.name=vm8" \
    -e "node.roles=master,data" \
    --mount type=bind,source=$HOME/elasticsearch-data,target=/var/elasticsearch-data \
    -e "path.data=/var/elasticsearch-data" \
    -e "ELASTIC_PASSWORD=elastic123" \
    -e "xpack.security.http.ssl.enabled=true" \
    -e "xpack.security.transport.ssl.enabled=true" \
    -e "xpack.security.http.ssl.verification_mode=certificate" \
    -e "xpack.security.transport.ssl.verification_mode=certificate" \
    --mount type=bind,source=$HOME/elastic-certificates.p12,target=/usr/share/elasticsearch/config/elastic-certificates.p12 \
    --mount type=bind,source=$HOME/elasticsearch/vm8/http.p12,target=/usr/share/elasticsearch/config/http.p12\
    -e "xpack.security.http.ssl.truststore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.truststore.path=/usr/share/elasticsearch/config/elastic-certificates.p12" \
    -e "xpack.security.http.ssl.keystore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.keystore.path=/usr/share/elasticsearch/config/elastic-certificates.p12" \
    -d docker.elastic.co/elasticsearch/elasticsearch:8.15.1

# Secondary node
docker run --name elastic8-db --network host \
    -e "discovery.type=multi-node" \
    -e "discovery.seed_hosts=192.168.122.8,192.168.122.9" \
    -e "network.host=192.168.122.9" \
    -e "node.name=vm9" \
    -e "node.roles=data" \
    --mount type=bind,source=$HOME/elasticsearch-data,target=/var/elasticsearch-data \
    -e "path.data=/var/elasticsearch-data" \
    -e "ELASTIC_PASSWORD=elastic123" \
    -e "xpack.security.http.ssl.enabled=true" \
    -e "xpack.security.transport.ssl.enabled=true" \
    -e "xpack.security.http.ssl.verification_mode=certificate" \
    -e "xpack.security.transport.ssl.verification_mode=certificate" \
    --mount type=bind,source=$HOME/elastic-certificates.p12,target=/usr/share/elasticsearch/config/elastic-certificates.p12 \
    --mount type=bind,source=$HOME/elasticsearch/vm9/http.p12,target=/usr/share/elasticsearch/config/http.p12\
    -e "xpack.security.http.ssl.truststore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.truststore.path=/usr/share/elasticsearch/config/elastic-certificates.p12" \
    -e "xpack.security.http.ssl.keystore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.keystore.path=/usr/share/elasticsearch/config/elastic-certificates.p12" \
    -d docker.elastic.co/elasticsearch/elasticsearch:8.15.1
```

For some reason, the truststore cannot be made to work with the CA file. 

We could use the `http.p12` or the `elastic-certificates.p12` for both http and transport if using `xpack.security.http.ssl.verification_mode=certificate`, which does not validate the host name or IP address, but in the example we are using a common one (`elastic-certificates.p12`) for the transport an a node specific one (`http.12`) for the http.

The bind address must be specified if multiple interfaces so that discovery process works using `network.host`.

The variable `cluster.initial_master_nodes` must be configured only in the master node.

In a two node cluster, it is important to have only one master eligible node, to avoid split brain. This is configured by setting the roles with `node.roles`.

## Recovery of data if master is loss

In a setup with two nodes but only one master eligible node, if the master is loss, the data node becomes unusable. If the secondary is booted again with the same `path.data` it will try to join the old UID of the cluster anyway, which will not succeed.

In case this happens, it is necessary to re-create a single node cluster using the `elastic-node` tool with `unsafe-bootstrap`. This tool requires the elasticsearch process to be stopped, so we must create a new container replacing the default command with a new one, changing the settings for the node roles, and then starting the node again.

```
# Run elasticsearch-node
docker run -it --name elastic8-db --network host \
    -e "discovery.type=multi-node" \
    -e "discovery.seed_hosts=192.168.122.9" \
    -e "cluster.initial_master_nodes=vm9" \
    -e "network.host=192.168.122.9" \
    -e "node.name=vm9" \
    -e "node.roles=master,data" \
    --mount type=bind,source=$HOME/elasticsearch-data,target=/var/elasticsearch-data \
    -e "path.data=/var/elasticsearch-data" \
    -e "ELASTIC_PASSWORD=elastic123" \
    -e "xpack.security.http.ssl.enabled=true" \
    -e "xpack.security.transport.ssl.enabled=true" \
    -e "xpack.security.http.ssl.verification_mode=certificate" \
    -e "xpack.security.transport.ssl.verification_mode=certificate" \
    --mount type=bind,source=$HOME/elastic-certificates.p12,target=/usr/share/elasticsearch/config/elastic-certificates.p12 \
    --mount type=bind,source=$HOME/elasticsearch/vm9/http.p12,target=/usr/share/elasticsearch/config/http.p12\
    -e "xpack.security.http.ssl.truststore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.truststore.path=/usr/share/elasticsearch/config/elastic-certificates.p12" \
    -e "xpack.security.http.ssl.keystore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.keystore.path=/usr/share/elasticsearch/config/elastic-certificates.p12" \
    docker.elastic.co/elasticsearch/elasticsearch:8.15.1 bin/elasticsearch-node unsafe-boostrap

# Rerun with new settings
docker run --name elastic8-db --network host \
    -e "discovery.type=multi-node" \
    -e "discovery.seed_hosts=192.168.122.9" \
    -e "cluster.initial_master_nodes=vm9" \
    -e "network.host=192.168.122.9" \
    -e "node.name=vm9" \
    -e "node.roles=master,data" \
    --mount type=bind,source=$HOME/elasticsearch-data,target=/var/elasticsearch-data \
    -e "path.data=/var/elasticsearch-data" \
    -e "ELASTIC_PASSWORD=elastic123" \
    -e "xpack.security.http.ssl.enabled=true" \
    -e "xpack.security.transport.ssl.enabled=true" \
    -e "xpack.security.http.ssl.verification_mode=certificate" \
    -e "xpack.security.transport.ssl.verification_mode=certificate" \
    --mount type=bind,source=$HOME/elastic-certificates.p12,target=/usr/share/elasticsearch/config/elastic-certificates.p12 \
    --mount type=bind,source=$HOME/elasticsearch/vm9/http.p12,target=/usr/share/elasticsearch/config/http.p12\
    -e "xpack.security.http.ssl.truststore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.truststore.path=/usr/share/elasticsearch/config/elastic-certificates.p12" \
    -e "xpack.security.http.ssl.keystore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.keystore.path=/usr/share/elasticsearch/config/elastic-certificates.p12" \
    -d docker.elastic.co/elasticsearch/elasticsearch:8.15.1
```

