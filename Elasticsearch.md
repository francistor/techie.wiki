References

`https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html`
`https://www.tutorialspoint.com/elasticsearch/index.htm`

## Elasticsearch installation in virtual machine

Follow the instructions in `https://www.elastic.co/guide/en/elasticsearch/reference/current/targz.html`. This will create a directory for all the files Elasticsearch uses, including data. For launching, execute

```
# If -d is omitted, will run in foreground. Use -p <name> to specify a name where the pid will be stored
./bin/elasticsearch -d
```

Normally, the following parameter in `sysctl` must be changed

```
sudo sysctl -w vm.max_map_count=262144
```

By default, Elastic requires authentication with username "elastic" and a password that is printed in the logs, and uses https. The certificate is stored under `config/certs/http_ca.crt`.

## Kibana installation in the same machine

Follow the instructions in `https://www.elastic.co/guide/en/kibana/current/targz.html`.

Notice that Kibana does not have the `-d` switch. Use `&` to launch in background.

Upon first execution, the logs will print a url that may be used to perform the Engagement between Kibana an Elastic. In that URL, the user will be propmpted for a token in the Elastic logs to configure Kibana to point to that instance.

## Disable security

In Elasticsearch, use the file in `config/elasticsearch.yml`

```
# By default Elasticsearch is only accessible on localhost. Set a different
# address here to expose this node on the network:
#
network.host: 0.0.0.0

# Disable security features
xpack.security.enabled: false

# The other properties for TLS etc. may remain unchanged
```

For Kibana, use `config/kibana.yml`.

To avoid the engaging process on an Elasticseach instance in which security has been disabled, change the following property, that is initially commented out.

```
# The URLs of the Elasticsearch instances to use for all your queries.
elasticsearch.hosts: ["http://localhost:9200"]
```

## Basic checkings

### Health

To check that the Elasticsearch instance is running, use this if security is enabled

```
# Provide the password that was printed in the startup log
curl --cacert $ES_HOME/config/certs/http_ca.crt -u elastic https://localhost:9200
```

Or simply like this, if security has been disabled
```
curl http://localhost:9200
```

### Index management

Get all indices `curl http://localhost:9200/_aliases?pretty=true` or `curl http://localhost:9200/_cat/indices`

### Insert document

There are many possibilities. One of them is POST with Content-Type "application/json" to the endpoint `<index-name>/_doc`. If no `_id` is specified, Elasticsearch will create one. Elasticsearch will create a version if not specified. You can specify a version externally, using version_type=external, and the document will be updated only if the new version is higher.

```
curl -X POST http://localhost:9200/cdr-manual/_doc -H "Content-Type: application/json" -d '{"AcctSessionId": "acct-session-id-1"}'
```

### Search document

The simplest way is using Lucene query syntax in a q query string. For instance, simply getting documents which contain any field which contains a specific value such as "LegacyClientId-1", across all indices

```
curl http://localhost:9200/_all/_search?q=LegacyClientId-1
```

If the search is to be done in a specific field

```
curl http://localhost:9200/_all/_search?q=ClientId:LegacyClientId-1
```

Using elastic query syntax (DSL) requires a post. For text queries

```
curl -H "Content-Type: application/json" -X POST http://localhost:9200/cdr*/_search -d '
{
   "query":{
      "match" : {
         "ClientId":"LegacyClientId-1"
      }
   }
}'
```

For number queries

```
curl -H "Content-Type: application/json" -X POST http://localhost:9200/cdr*/_search -d '
{
   "query":{
      "term" : {
         "BytesUp":0
      }
   }
}'
```

## Look for data using Kibana

The URL is `http://<server-name>:5601`

Go to "Analytics", "Discover" and then create a query.



