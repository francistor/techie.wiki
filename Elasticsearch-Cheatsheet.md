### Change kernel setting

```
printf "vm.max_map_count=262144\n" | sudo tee -a /etc/sysctl.conf
sudo sysctl -w vm.max_map_count=262144
```

### View certificate

```
echo | \
    openssl s_client -connect 192.168.122.8:9200 2>/dev/null | \
    openssl x509 -text
```

### Health
Cluster info
```
curl -k -u elastic:elastic123 https://localhost:9200/
```

Nodes
```
curl -k -u elastic:elastic123 https://localhost:9200/_cat/nodes
```

Cluster health
```
curl -k -u elastic:elastic123 https://localhost:9200/_cluster/health
```

### Preparation

Create index templates

```
curl -k -u elastic:elastic123 -H "Content-Type: application/json"  -X PUT https://localhost:9200/_template/sessions_template -d '{"index_patterns": ["sessions"],"settings": {"number_of_shards": 1,"index.merge.scheduler.max_thread_count": 1,"index.refresh_interval": "15s"},"mappings": {"_source": {"enabled": true},"properties": {"EventDateUTC": {"type": "date"},"StartDateUTC": {"type": "date"},"AcctSessionId": {"type": "keyword"},"LegacyClientId": {"type": "keyword"},"Service": {"type": "keyword"},"PlanName": {"type": "keyword"},"AcctReason": {"type": "keyword"},"Phone": {"type": "keyword"},"Class": {"type": "keyword"},"NASPort": {"type": "long"},"NASIPAddress": {"type": "keyword"},"BRAS": {"type": "keyword"},"DSLAM": {"type": "keyword"},"NASPortId": {"type": "keyword"},"UserName": {"type": "keyword"},"IPAddress": {"type": "ip"},"IPv6DelegatedPrefix": {"type": "keyword"},"MACAddress": {"type": "keyword"},"BytesUp": {"type": "long"},"BytesDown": {"type": "long"},"IPv6BytesUp": {"type": "long"},"IPv6BytesDown": {"type": "long"},"DurationSecs": {"type": "long"},"AcctStatusType": {"type": "integer"},"TerminateCause": {"type": "keyword"},"ClientId": {"type": "keyword"},"RadiusHost": {"type": "keyword"},"IPv6InterfaceId": {"type": "keyword"},"IPv6WANPrefix": {"type": "keyword"}}}}'

curl -k -u elastic:elastic123 -H "Content-Type: application/json" -X PUT https://localhost:9200/_template/cdr_template -d '{"index_patterns": ["cdr*"],"settings": {"number_of_shards": 1,"index.lifecycle.name": "cdr_policy","index.merge.scheduler.max_thread_count": 1,"index.refresh_interval": "15s"},"mappings": {"_source": {"enabled": true},"properties": {"EventDateUTC": {"type": "date"},"StartDateUTC": {"type": "date"},"AcctSessionId": {"type": "keyword"},"LegacyClientId": {"type": "keyword"},"Service": {"type": "keyword"},"PlanName": {"type": "keyword"},"AcctReason": {"type": "keyword"},"Phone": {"type": "keyword"},"Class": {"type": "keyword"},"NASPort": {"type": "long"},"NASIPAddress": {"type": "keyword"},"BRAS": {"type": "keyword"},"DSLAM": {"type": "keyword"},"NASPortId": {"type": "keyword"},"UserName": {"type": "keyword"},"IPAddress": {"type": "ip"},"IPv6DelegatedPrefix": {"type": "keyword"},"MACAddress": {"type": "keyword"},"BytesUp": {"type": "long"},"BytesDown": {"type": "long"},"IPv6BytesUp": {"type": "long"},"IPv6BytesDown": {"type": "long"},"DurationSecs": {"type": "long"},"AcctStatusType": {"type": "integer"},"TerminateCause": {"type": "keyword"},"ClientId": {"type": "keyword"},"RadiusHost": {"type": "keyword"},"IPv6InterfaceId": {"type": "keyword"},"IPv6WANPrefix": {"type": "keyword"}}}}'
```

### View configuration

View templates (legacy)
```
curl -k -u elastic:elastic123 https://localhost:9200/_cat/templates
```
Specific template (legacy)
```
curl -k -u elastic:elastic123  https://localhost:9200/_template/cdr_template
```
View index templates
```
curl -k -u elastic:elastic123  https://localhost:9200/_index_template | jq '.index_templates[].name'
```
Specific index template
```
curl -k -u elastic:elastic123  https://localhost:9200/_index_template/cdr_template
```
Get indices
```
curl -k -u elastic:elastic123 https://localhost:9200/_cat/indices
```
View an specific index settings
```
curl -k -u elastic:elastic123 https://192.168.122.8:9200/<index-name>
```

### Search

CDR with a specific field value, e.g. NASPort is 17. Notice the wildcard
```
curl -k -u elastic:elastic123 https://192.168.122.8:9200/cdr*/_search?q=NASPort:17
```
