## Elasticsearch cluster with Docker containers

Using Elasticsearch with TLS enabled requires having certificates and keys in all the nodes, both for "http" (external requests, on port 9200) and "transport" (internal communication, on port 9300). Those certificates and keys may be generated externally, copied to the appropriate locations and being pointed to in some configuration variables. 

Here, a method for generating them using the Elasticsearch tools, and installing them in two nodes, is described. This is only one of the possible options. We'll be using .p12 stores without password, since it cannot be configured in a file (or environment variable), which complicates the Docker installation.

We'll first launch an instrumental Elasticsearch container, just for certificate generation

```
# Instrumental container for creating the certificates
docker run -d --name elastic-cert \
    -e "ELASTIC_PASSWORD=elastic123" \
    -d docker.elastic.co/elasticsearch/elasticsearch:8.15.1
```

Then, we generate the root CA key and certificate
```
docker exec -it elastic-cert /usr/share/elasticsearch/bin/elasticsearch-certutil ca --pem --out /usr/share/elasticsearch/elastic-stack-ca.zip
docker exec -it elastic-cert unzip /usr/share/elasticsearch/elastic-stack-ca.zip
```

Now, we generate the certificates for each instance, following the interactive session. One certificate/key set should be generated for each node

```
docker exec -it elastic-cert /usr/share/elasticsearch/bin/elasticsearch-certutil http
```

The generated material can be dowloaded like this

```
# Download the generated material
# directories ca (root certificate), and for each instance
docker cp elastic-cert:/usr/share/elasticsearch/elastic-stack-ca.zip . && unzip elastic-stack-ca.zip
docker cp elastic-cert:/usr/share/elasticsearch/elasticsearch-ssl-http.zip . && unzip elasticsearch-ssl-http.zip
```

The following command shows how to launch a container

```
docker run --name elastic8-db -p 9200:9200 -p 9300:9300 \
    -e "discovery.type=multi-node" \
    -e "discovery.seed_hosts=192.168.122.8,192.168.122.9" \
    -e "node.name=vm8" \
    -e "node.roles=master,data" \
    -e "ELASTIC_PASSWORD=elastic123" \
    -e "xpack.security.http.ssl.enabled=true" \
    -e "xpack.security.transport.ssl.enabled=true" \
    -e "xpack.security.http.ssl.verification_mode=certificate" \
    -e "xpack.security.transport.ssl.verification_mode=certificate" \
    --mount type=bind,source=$HOME/elasticsearch/vm8/http.p12,target=/usr/share/elasticsearch/config/http.p12\
    -e "xpack.security.http.ssl.keystore.path=/usr/share/elasticsearch/config/http.p12" \
    -e "xpack.security.transport.ssl.keystore.path=/usr/share/elasticsearch/config/http.p12" \
    -d docker.elastic.co/elasticsearch/elasticsearch:8.15.1
```
