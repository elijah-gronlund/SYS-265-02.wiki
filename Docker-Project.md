---

This is dedicated to my docker project on an Elk stack with elasticsearch, logstash, and kibana. 

---

- first we have to increase the amount of memory cap we have for an ELK stack 

- `sudo sysctl -w vm.max_map_count=262144`
- `echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf`

---
### Compose File 

- Now we ave to make our directory for the compose and create the compose
- `mkdir elk`
- `sudo vi docker-compose.yml`

- This should be the contents of the file
```
services:
  elasticsearch:
    image: elasticsearch:8.11.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
    networks:
      - elk

  logstash:
    image: logstash:8.11.0
    container_name: logstash
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
      - ./logstash/config/logstash.yml:/usr/share/logstash/config/logstash.yml
    ports:
      - "5044:5044"
      - "9600:9600"
    environment:
      - LS_JAVA_OPTS=-Xmx256m -Xms256m
    networks:
      - elk
    depends_on:
      - elasticsearch

  kibana:
    image: kibana:8.11.0
    container_name: kibana
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    networks:
      - elk
    depends_on:
      - elasticsearch

networks:
  elk:
    driver: bridge

volumes:
  elasticsearch_data:
```
---
### Logstash Configs 
- We need two new directories and two new files
```
mkdir -p logstash/pipeline
mkdir -p logstash/config

sudo vi logstash/config/logstash.yml
```
- This file will contain the following 
```
http.host: "0.0.0.0"
xpack.monitoring.elasticsearch.hosts: ["http://elasticsearch:9200"]
```
- The second file is as follows 
- `sudo vi logstash/pipeline/logstash.conf`
```
input {
  beats {
    port => 5044
  }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "logstash-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

### Start up the ELK stack `docker-compose up -d`
---
### Check Installation and status

---
```
# This commands checks elaticsearch
- curl http://localhost:9200

# Check Kibana (wait a minute for it to start)
- curl http://localhost:5601

```


### Accessing Kibana/elastic

- Navigate to http://localhost:5601 
- or http://IP_ADDRESS:5601

---



---
```
### Useful/helpful commands

#View logs:
- bashdocker-compose logs -f

#Stop the stack:
- bashdocker-compose down

#Stop and remove volumes:
- bashdocker-compose down -v

#Restart services:
- bashdocker-compose restart
```