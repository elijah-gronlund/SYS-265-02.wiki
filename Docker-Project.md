---

This is dedicated to my docker project on an Elk stack with elasticsearch, logstash, and kibana, with Filebeat for logs

---
## Part 1 Installation 
---
### Step 1 Configs

- first we have to increase the amount of memory cap we have for an ELK stack 

- `sudo sysctl -w vm.max_map_count=262144`
- `echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf`

---
### Step 2 Compose File 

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
      - ES_JAVA_OPTS=-Xms256m -Xmx256m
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
      - XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY=your_first_32_char_key_here
      - XPACK_REPORTING_ENCRYPTIONKEY=your_second_32_char_key_here
      - XPACK_SECURITY_ENCRYPTIONKEY=your_third_32_char_key_here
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
### Step 3 Logstash Configs 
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
---
Step 4 Kibana Encryption Key 
- Replace these following keys with the three `your_x_x_char_key_here`  
```
openssl rand -hex 32
openssl rand -hex 32
openssl rand -hex 32
```
---
### Step 5 logstash Configs 
```
# Create directories from inside the elk-stack directory
mkdir -p logstash/pipeline
mkdir -p logstash/config

# Create Logstash config file
sudo vi logstash/config/logstash.yml
```
- Contents of logstash.yml 
```
http.host: "0.0.0.0"
xpack.monitoring.elasticsearch.hosts: ["http://elasticsearch:9200"]
```
- Create pipeline configs
- `sudo vi logstash/pipeline/logstash.conf`
- add the following 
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
---
### Step 6 Start & Check Installation status

- `sudo docker-compose up -d`
- this will take a while 
---
### Step 7 Verify Stack is working 

```
# Check all containers are up
docker-compose ps

# Check Elasticsearch (wait ~1 minute after starting)
curl http://localhost:9200

# Check cluster health
curl http://localhost:9200/_cluster/health?pretty
```

### step 8  Accessing Kibana/elastic

- Navigate to http://localhost:5601 
- or http://IP_ADDRESS:5601
---
Part 2 Kibana Setup & Configuration 


---
### Useful/helpful commands

```
#View logs:
- bashdocker-compose logs -f

#Stop the stack:
- bashdocker-compose down

#Stop and remove volumes:
- bashdocker-compose down -v

#Restart services:
- bashdocker-compose restart
```