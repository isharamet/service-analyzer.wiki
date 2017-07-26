Simple deployment with [Docker Compose](https://docs.docker.com/compose/)Docker Compose:

```yaml
version: '2'

volumes:
  elasticsearch-data:
    driver: local

services:
  registry:
    image: consul:0.8.5
    ports:
        - "8500:8500"
        - "8300:8300"
    command: "agent -server -bootstrap-expect=1 -ui -client 0.0.0.0  -raft-protocol=3"
    environment:
        - 'CONSUL_LOCAL_CONFIG={"leave_on_terminate": true}'
    restart: always

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:5.5.0
    environment:
      - xpack.security.enabled=false
    ports:
        - "9200:9200"
    volumes:
      - elasticsearch-data:/usr/share/elasticsearch/data
    restart: always

  analyzer:
    image: reportportal/service-analyzer
    environment:   
      - RP_REGISTRY=consul
      - RP_CONSUL.TAGS=urlprefix-/analyzer opts strip=/analyzer
      - RP_CONSUL.ADDRESS=registry:8500       
      - RP_SERVER.PORT=8080
      - RP_ELASTICSEARCH.HOSTS=http://elasticsearch:9200
    ports:
        - "8080:8080"
    depends_on:
      - registry
      - elasticsearch
    restart: always
```