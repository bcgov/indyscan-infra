# indyscan.io deployment

### app-indyscan
- Docker compose to run indyscan against BCovrin network
- Spins up all of necessary services in docker, including ELK
- Does not include load balancer

The separate Traefik proxy in `app-indyscan/docker-compose.proxy.yml` requires
Docker Engine 19.03 or newer (Docker API v1.40 or newer).

### Elasticsearch resources

The Elasticsearch container is limited to 1.5 CPUs and given a CPU share weight
of 256. The CPU limit is a hard ceiling; the share weight affects its priority
relative to competing containers when the host is busy. Elasticsearch sizes its
thread pools for two processors and uses a 1 GB JVM heap. Adjust these values in
`app-indyscan/docker-compose.elastic.yml` for your host and workload.

From `app-indyscan`, apply changes by recreating Elasticsearch:

```sh
docker compose up -d --no-deps indyscan-elasticsearch
```

Recreation briefly interrupts Elasticsearch, but preserves its named data volume.
CPU limits depend on the container runtime and cgroup configuration; verify that
the runtime applies them, particularly with rootless containers. A tight CPU
limit can slow indexing and queries. Inspect workload and rejected requests with:

```sh
curl 'localhost:9200/_nodes/hot_threads'
curl 'localhost:9200/_cat/thread_pool?v&h=name,active,queue,rejected'
```
