## Filebeat
### Steps
1. Download and install filebeat-6.4.2-x86_64.rpm (In each VM where runs spring boot applications. Core(nagad-app1-6), Web(nagad-web1-3), Clearing(nagad-clr1-4), DMZ(nagad-ussd1-3) )
1. Change the configuration file(filebeat.yml) accordingly
```shell
#=========================== Filebeat inputs =============================
filebeat.inputs:
- type: log
 
  # Change to true to enable this input configuration.
  enabled: true
paths:
    - /var/log/mfs/*/logs/applogs/*mfs-app1-INST_1.log
    - /var/log/mfs/*/logs/applogs/*mfs-app1-INST_2.log
    - /var/log/mfs/*/logs/applogs/*mfs-app1-INST_3.log
    - /var/log/mfs/*/logs/applogs/*mfs-app1-INST_4.log
    - /var/log/mfs/*/logs/applogs/*mfs-app1-INST_5.log
#For USSD:
    - /var/log/mfs/*/logs/applogs/*mfs-ussd1-teletalk.log
    - /var/log/mfs/*/logs/applogs/*mfs-ussd1-robi.log
    - /var/log/mfs/*/logs/applogs/*mfs-ussd1-gp.log
    - /var/log/mfs/*/logs/applogs/*mfs-ussd1-banglalink.log
    - /var/log/mfs/*/logs/applogs/*mfs-ussd1-airtel.log
multiline.pattern: '^[0-9]{4}-[0-9]{2}-[0-9]{2}\s[0-9]{2}:[0-9]{2}:[0-9]{2}\.[0-9]{3}\s-\s(((\[\w+-[0-9]{1,5}\])|(\[\w+-[0-9]{1,5}\s\w+-[0-9]{1,5}\])|(\[\w+-[0-9]{1,5}\s\w+\])))'
multiline.negate: true
multiline.match: after
  
#============================= Filebeat modules ===============================
filebeat.config.modules:
  path: ${path.config}/modules.d/*.yml
  reload.enabled: false
 
 
#----------------------------- Logstash output --------------------------------
output.logstash:
   hosts: ["mfs-ops1:5044"]
```

## Logstash

### Steps
1. Download and install logstash-6.4.2.rpm in operation (nagad-ops1) server
1. Open port 5044 to get access from Core, Web, Clering and DMZ. 
1. Check '/etc/logstash/pipelines.yml' file.

```Shell
- pipeline.id: main
   path.config: "/etc/logstash/conf.d/*.conf"
```

4. Configure '/etc/logstash/conf.d/logstash-simple.conf' 

```shell
input {
  beats {
    port => 5044
  }
}
filter {
     if [source] != "" {
        grok{
           match => { "source" => "\/var\/log\/mfs\/%{WORD:kpp.component}\/logs\/applogs\/%{WORD}-%{WORD}-%{WORD}-%{WORD:kpp.instance}\.log"}
       }
     }
 
    mutate {
        add_field => { "kpp.beat.host.name" => "" }
        add_field => { "kpp.beat.name" => "" }
        add_field => { "kpp.beat.version" => "" }
        }
 
     mutate {
            copy => { "[beat][hostname]" => "[kpp][beat][host][name]" }
            copy => { "[beat][name]" => "[kpp][beat][name]" }
            copy => { "[beat][version]" => "[kpp][beat][version]" }
        }
 
    grok {
        match => {
            "message" => "^%{TIMESTAMP_ISO8601:timestamp}%{TYPE_PATTERN}"
        }
    }
 
    if "_grokparsefailure" in [tags] {
        grok {
            match => {
                "message" => "^%{TIMESTAMP_ISO8601:timestamp}%{SHORT_PATTERN}"
            }
        }
    }else if([kpp.api.type] == "RES"){
        grok {
            match => {
                "kpp.logmessage" => "%{RES_PATTERN}"
            }
        }
    }else if([kpp.api.type] == "REQ"){
        grok {
            match => {
                "kpp.logmessage" => "%{REQ_PATTERN}"
            }
        }
             
    }

 
 date {
     match => ["timestamp", "ISO8601"]
     target => "@timestamp"
  }
}
 
output {
  elasticsearch {
    hosts => ["http://mfs-ops1:9200"]
    index => "mfs-app-logs"
  }
}
```

4.  Create  new pattern file  '/usr/share/logstash/vendor/bundle/jruby/2.3.0/gems/logstash-patterns-core-4.1.2/patterns/mfspatterns'

```Shell
MFSHEADER %{SPACE}-%{SPACE}\[%{GREEDYDATA:kpp.thread}\]%{SPACE}-%{SPACE}\[%{WORD:kpp.loglevel}%{SPACE}\]%{SPACE}-%{SPACE}%{JAVACLASS:kpp.logger}%{SPACE}-%{SPACE}CID\[%{GREEDYDATA:kpp.cid}\]%{SPACE}-%{SPACE}UID\[%{GREEDYDATA:kpp.uid}\]%{SPACE}-%{SPACE}\[%{WORD:kpp.api.type}\]%{GREEDYDATA:kpp.logmessage}
 
TYPE_PATTERN %{SPACE}-%{SPACE}\[%{GREEDYDATA:kpp.thread}\]%{SPACE}-%{SPACE}\[%{WORD:kpp.loglevel}%{SPACE}\]%{SPACE}-%{SPACE}%{JAVACLASS:kpp.logger}%{SPACE}-%{SPACE}CID\[%{GREEDYDATA:kpp.cid}\]%{SPACE}-%{SPACE}UID\[%{GREEDYDATA:kpp.uid}\]%{SPACE}-%{SPACE}\[%{WORD:kpp.api.type}\]%{GREEDYDATA:kpp.logmessage}
 
SHORT_PATTERN %{SPACE}-%{SPACE}\[%{GREEDYDATA:kpp.thread}\]%{SPACE}-%{SPACE}\[%{WORD:kpp.loglevel}%{SPACE}\]%{SPACE}-%{SPACE}%{JAVACLASS:kpp.logger}%{SPACE}-%{SPACE}CID\[%{GREEDYDATA:kpp.cid}\]%{SPACE}-%{SPACE}UID\[%{GREEDYDATA:kpp.uid}\]%{SPACE}-%{SPACE}%{GREEDYDATA:kpp.logmessage}
 
RES_PATTERN %{SPACE}%{WORD:kpp.api.method}%{SPACE}%{PATH:kpp.api.path}(\?%{GREEDYDATA:kpp.api.requestparams}|%{GREEDYDATA:kpp.api.requestparams})%{SPACE}%{NUMBER:kpp.api.response.status}%{SPACE}%{NUMBER:kpp.api.response.time:int}ms%{GREEDYDATA:kpp.logmessage}
 
REQ_PATTERN %{SPACE}%{WORD:kpp.api.method}%{SPACE}%{PATH:kpp.api.path}%{SPACE}%{GREEDYDATA:kpp.logmessage}
```
## Elasticsearch

### Steps
1. Download and install elasticsearch-6.4.2.rpm in operation (mfs-ops1) server
1. Configure elasticsearch.yml file (Dir: /etc/elasticsearch/)

```Shell
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 0.0.0.0
```
## Kibana
1. Download and install kibana-6.4.2-x86_64.rpm in operation (mfs-ops1) server
1. Configure kibana.yml file (Dir: /etc/kibana/)

```Shell
server.port: 5601
server.host: "0.0.0.0"
elasticsearch.url: "http://localhost:9200"
logging.dest: /var/log/kibana/kibana-app-log.log
```
3. Open port 5601 to access kibana



