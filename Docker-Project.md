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
### Step 1 Verify Elasticsearch 
1. Click the menu -> **Management** -> **Stack Management **
2. Click **Index Management**
3. You should see system indices (.kibana*, .apm*, etc.) all showing green health status
4. Yellow status is normal on single-node setups

### Step 2 Create a Data View for Logstash Data 
Filebeat will ship logs(part3) to `logstash-*` indices:
1. Go to **Management → Stack Management → Data Views**
2. Click **"Create data view"**
3. Configure:
    - Name: Logstash
    - Index pattern: logstash-*
    - Timestamp field: @timestamp
4. Click "Save data view to Kibana"

### Step 3 Explore data 
1. Click menu → Analytics → Discover
2. Select logstash-* from the data view dropdown
3. Set the time range to Last 1 hour (top right)
4. You should see log entries flowing in
---
## Part 3 installing & config Filebeat
---
- MUST BE INSTALLED ON ALL MACHINES YOU WANT TO MONITOR

### Step 1 Install Filebeat 
``` 
# Add Elastic GPG key
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -

# Add Elastic repository
echo "deb https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list

# Update and install
sudo apt update
sudo apt install filebeat -y
```
### Step 2 Config Filebeat

- `Sudo vi /etc/filebeat/filebeat.yml`
- Comment out entire contents and put this at the bottom 
```
filebeat.config.modules:
  path: ${path.config}/modules.d/*.yml
  reload.enabled: false

filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/syslog
    - /var/log/auth.log
    - /var/log/*.log
  fields:
    source_type: ubuntu_system
    host_ip: 10.0.5.12

output.logstash:
  hosts: ["10.0.5.12:5044"]
```
### Step 3 Load ingest pipelines into elastic 
- Filebeat outputs into logstach not directly elasticsearch, these must be done seperatly 
```
# Load ingest pipelines
sudo filebeat setup --pipelines --modules system \
  -E 'output.logstash.enabled=false' \
  -E 'output.elasticsearch.enabled=true' \
  -E 'output.elasticsearch.hosts=["YOUR_ELK_SERVER_IP:9200"]'

# Load index templates
sudo filebeat setup --index-management \
  -E 'output.logstash.enabled=false' \
  -E 'output.elasticsearch.enabled=true' \
  -E 'output.elasticsearch.hosts=["YOUR_ELK_SERVER_IP:9200"]'

# Load dashboards
sudo filebeat setup --dashboards \
  -E 'output.logstash.enabled=false' \
  -E 'output.elasticsearch.enabled=true' \
  -E 'output.elasticsearch.hosts=["YOUR_ELK_SERVER_IP:9200"]'
```
### Step 4 Set file permission and access
```
# Fix log file permissions
sudo chmod 644 /var/log/syslog
sudo chmod 644 /var/log/auth.log

# Add filebeat to adm group for log access
sudo usermod -aG adm filebeat

# Clear the Filebeat registry to force re-reading of all files
sudo systemctl stop filebeat
sudo rm -rf /var/lib/filebeat/*
```
### Step 5 enable system module 
```
sudo filebeat modules enable system

# Verify it's enabled
sudo filebeat modules list
```
### step 6 Test Configuration 
```
sudo filebeat test config
sudo filebeat test output
```
### Step 7 Start Filebeat 
```
sudo systemctl enable filebeat
sudo systemctl start filebeat

# Verify it's running
sudo systemctl status filebeat

# Watch logs for confirmation
sudo journalctl -u filebeat -f | grep -E "harvester|published|events|error"
```
### Step 8 verify data in Elasticsearch 
```
# Check indices exist
curl http://YOUR_ELK_SERVER_IP:9200/_cat/indices?v

# Should show logstash-YYYY.MM.DD with document count > 0
```
--- 
## Part 4 Setting up Alerts in Kibana

### Step 1 Configure Encryption keys NEEDED FOR ALERTING 
- "Additional setup required means you still have not configured encryption keys yet. In order to use alerting you must have them set in `docker-compose.yml` there need to be three keys (See part 1 step3,4)
```
cd ~/elk-stack
sudo docker-compose restart kibana
```
### Step 2 Create failed login alert 

1. Go to Management → Stack Management → Rules
2. Click "Create rule"
3. Select Elasticsearch query → Metric threshold or Elasticsearch query
4. Configure conditions:
    - When: Document count
    - IS ABOVE: 5 → Alert (red)
    - IS ABOVE: 2 → Warning (yellow)
    - FOR THE LAST: 5 minutes
5. Add query:
```
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "event.action": "ssh_login"
          }
        },
        {
          "match": {
            "event.outcome": "failure"
          }
        }
      ]
    }
  }
}
```
6. Add Action -> Select Index: 
    - Index: `alert-failed-logins`
    - Document to index:
```
{
  "rule_name": "{{rule.name}}",
  "alert_time": "{{date}}",
  "failed_login_count": "{{context.hits}}",
  "threshold_exceeded": true,
  "message": "Detected {{context.hits}} failed login attempts in the last 5 minutes"
}
```
7. Click Save
### Step 3 test Alerts
```
# Generate failed SSH login attempts (run 6+ times)
ssh wronguser@localhost

# After triggering, check for alert documents
curl http://YOUR_ELK_SERVER_IP:9200/alert-failed-logins/_search?pretty
```
---
### Useful/helpful commands

```
# View all container logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f elasticsearch
docker-compose logs -f logstash
docker-compose logs -f kibana

# Stop the stack
docker-compose down

# Stop and remove all data volumes
docker-compose down -v

# Restart all services
docker-compose restart

# Check running containers
docker ps

# Check memory usage
free -h
docker stats --no-stream

# Check Elasticsearch health
curl http://YOUR_ELK_SERVER_IP:9200/_cluster/health?pretty

# List all indices
curl http://YOUR_ELK_SERVER_IP:9200/_cat/indices?v

# Check Filebeat status
sudo systemctl status filebeat
sudo journalctl -u filebeat -f
```
---
###Troubleshooting 

- Filebeat not sending data 
```
# Check Filebeat is running
sudo systemctl status filebeat

# Check for errors
sudo journalctl -u filebeat -n 30 --no-pager

# Verify correct port (must be 5044, NOT 5601)
grep "hosts:" /etc/filebeat/filebeat.yml

# Test connection to Logstash
nc -zv YOUR_ELK_SERVER_IP 5044

# Reset registry if harvester shows 0 files
sudo systemctl stop filebeat
sudo rm -rf /var/lib/filebeat/*
sudo systemctl start filebeat
```
### no data in Kibana
```
# Check which indices have data
curl http://YOUR_ELK_SERVER_IP:9200/_cat/indices?v

# Data goes to logstash-* NOT filebeat-*
# Make sure your Data View uses: logstash-*
```
### Permission denied 
```
sudo chmod 644 /var/log/syslog
sudo chmod 644 /var/log/auth.log
sudo usermod -aG adm filebeat
sudo systemctl restart filebeat
```
