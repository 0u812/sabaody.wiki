ES:
* [Increase OS mmapfs size](https://www.elastic.co/guide/en/elasticsearch/reference/current/vm-max-map-count.html):
```
sudo sysctl -w vm.max_map_count=262144
```
* Enable memory locking:
```
sudo ulimit -l unlimited
```
* Run with env vars:
```
ES_HEAP_SIZE=4g MAX_LOCKED_MEMORY=unlimited bin/elasticsearch
```