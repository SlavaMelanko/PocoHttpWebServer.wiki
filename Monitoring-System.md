A system monitor is a software component used to monitor resources and performance in a computer system.

# Docker

## [Prometheus](https://prometheus.io/docs/introduction/overview/)

Running Prometheus on Docker

``` bash
docker run -p 9090:9090 -v ~/Development/Projects/PocoHttpWebServer/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus
```

Open `http://localhost:9090/` in a browser

## [Prometheus Node Exporter](https://github.com/prometheus/node_exporter)

``` bash
docker run -p 9100:9100 prom/node-exporter
```

## [Grafana](http://docs.grafana.org/installation/docker/)

``` bash
docker run -i -p 3000:3000 grafana/grafana
```

Credentials: admin / qweqwe

1. Add `Data Source`, select `Prometheus` and enter Node Exporter URL
2. Import dashboard, e.g. [6126](https://grafana.com/dashboards/6126)

# Docker Compose

## Run

``` bash
cd $PROJECT/prometheus
docker-compose up
```

## Stop

``` bash
^CGracefully stopping... (press Ctrl+C again to force)
Stopping grafana       ... done
Stopping node-exporter ... done
Stopping prometheus    ... done
```

# Links

* [Source #1](https://www.digitalocean.com/community/tutorials/how-to-install-prometheus-using-docker-on-centos-7)
* [Source #2](https://habr.com/company/otus/blog/341862/)
* [Source #3](https://github.com/feinstruktur/blogpost-prometheus/blob/master/docker-compose.yml)