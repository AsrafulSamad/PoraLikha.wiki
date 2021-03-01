## Node Exporter

1. Download and extract node_exporter-0.17.0-rc.0.linux-amd64.tar.gz. (It should be installed in each VM)
1. Create start and kill script within '*/node_exporter-0.17.0-rc.0.linux-amd64 '
1. Open port 9100 to get metrics data from operation (mfs-ops1) server.
1. Add below configuration in prometheus.yml file (mfs-ops1).

```Shell
- job_name: 'mfs-app1'
  static_configs:
   - targets: ['mfs-app1:9100']
- job_name: 'mfs-web1'
  static_configs:
   - targets: ['mfs-web1:9100']
- job_name: 'mfs-clr1'
  static_configs:
   - targets: ['mfs-clr1:9100']
- job_name: 'mfs-redis1'
  static_configs:
   - targets: ['mfs-redis1:9100']
 
.............
.............
```

## Redis Exporter

1. Download and extract redis_exporter-v0.22.0.linux-amd64.tar.gz
1. Create start script (Contains "./redis_exporter REDIS_ADDR=redis1.kpp.com:26379,REDIS_PASSWORD=123456")
1. Add below configuration in prometheus.yml file (mfs-ops1).

```Shell
- job_name: 'redis1'
    static_configs:
      - targets: ['mfs-redis1:9121']
.............
.............
```

