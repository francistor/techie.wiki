References

`https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html`
`https://www.tutorialspoint.com/elasticsearch/index.htm`

## Elasticsearch installation in virtual machine

Follow the instructions in `https://www.elastic.co/guide/en/elasticsearch/reference/current/targz.html`. This will create a directory for all the files Elasticsearch uses, including data. For launching, execute

```
# If -d is omitted, will run in foreground. Use -p <name> to specify a name where the pid will be stored
./bin/elasticsearch -d
```

By default, Elastic requires authentication with username "elastic" and a password that is printed in the logs, and uses https. The certificate is stored under `config/certs/http_ca.crt`.



## Kibana installation in the same machine

Engagement

## Disable security

## Basic checkings

### Health

### Index management

### Insert document

### Search document

## Look for data using Kibana