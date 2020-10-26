# 场景
单台redis节点的qps一般在2万以内时，性能可以接受（[负载案例](https://segmentfault.com/a/1190000019839795)）。
假如热点key，hash到同一个redis节点，会导致单节点导致负载过大。

# 解决的一些思路
一种是redis集群随着服务器一起scale，在保证key的唯一性的前提下，对key进行变形，例如ITEM_CACHE_12345这个key，存放时，分为ITEM_CACHE_12345_0，ITEM_CACHE_12345_1,ITEM_CACHE_12345_2，ITEM_CACHE_12345_3... 这种对于读远大于更新和写的场景可以使用。否则更新缓存的代价太大。

另一种是对高频数据在jvm建立缓存，例如top100这种热点数据，直接放进jvm内存中，使用[jetCache](https://github.com/alibaba/jetcache)
 

