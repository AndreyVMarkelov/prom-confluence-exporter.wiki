The Confluence plug-in _Prometheus Exporter For Confluence_ exposes Confluence JVM and application metrics for pull by [Prometheus](https://prometheus.io/).

### [Installation and upgrade:](#installation)

Open Confluence's plug-in manager, and in the Find new add-ons section search for _Prometheus Exporter For Confluence_ and click Install. Alternatively, you can start from the Atlassian Marketplace page of [Prometheus Exporter For Confluence](https://marketplace.atlassian.com/plugins/ru.andreymarkelov.atlas.plugins.prom-confluence-exporter).

### [Usage:](#usage)

After plug-in is successfully installed the following link can be used to expose metrics: _<baseurl>/plugins/servlet/prometheus/metrics_

The _prometheus.yml_ settings looks like:
```
scrape_configs:
  - job_name: 'confluence'
    scheme: https # change to http if don't you have https
    metrics_path: '/<your_confluence_context_path>/plugins/servlet/prometheus/metrics'
    static_configs:
      - targets: ['myhost:1990'] # Confluence host and port you serve
```

Optionally you can configure secret token to allow access only by token. On _Confluence administration_ locate and click _Prometheus Exporter Settings_. In opened window specify secret token. The scrape URL will be then: _<baseurl>/plugins/servlet/prometheus/metrics?token=secrettoken_. See, example:
<center><img src="conf-settings.png-2.png"/></center>

then prometheus.yml settings should looks like:
```
  - job_name: 'confluence'
    scheme: https # change to http if don't you have https
    metrics_path: '/<your_confluence_context_path>/plugins/servlet/prometheus/metrics'
    params:
         token: ['1234567890'] # I'd reccomend use 128 symbol lenght long [A-Za-z0-9]
    static_configs:
      - targets: ['myhost:1990'] # Confluence host and port you serve
```

### [Metrics:](#metrics)

```
# HELP jvm_threads_current Current thread count of a JVM
# TYPE jvm_threads_current gauge
jvm_threads_current 96.0
# HELP jvm_threads_daemon Daemon thread count of a JVM
# TYPE jvm_threads_daemon gauge
jvm_threads_daemon 76.0
# HELP jvm_threads_peak Peak thread count of a JVM
# TYPE jvm_threads_peak gauge
jvm_threads_peak 169.0
# HELP jvm_threads_started_total Started thread count of a JVM
# TYPE jvm_threads_started_total counter
jvm_threads_started_total 369.0
# HELP jvm_threads_deadlocked Cycles of JVM-threads that are in deadlock waiting to acquire object monitors or ownable synchronizers
# TYPE jvm_threads_deadlocked gauge
jvm_threads_deadlocked 0.0
# HELP jvm_threads_deadlocked_monitor Cycles of JVM-threads that are in deadlock waiting to acquire object monitors
# TYPE jvm_threads_deadlocked_monitor gauge
jvm_threads_deadlocked_monitor 0.0
# HELP jvm_gc_collection_seconds Time spent in a given JVM garbage collector in seconds.
# TYPE jvm_gc_collection_seconds summary
jvm_gc_collection_seconds_count{gc="PS Scavenge",} 394.0
jvm_gc_collection_seconds_sum{gc="PS Scavenge",} 5.369
jvm_gc_collection_seconds_count{gc="PS MarkSweep",} 9.0
jvm_gc_collection_seconds_sum{gc="PS MarkSweep",} 3.978
# HELP jvm_memory_bytes_used Used bytes of a given JVM memory area.
# TYPE jvm_memory_bytes_used gauge
jvm_memory_bytes_used{area="heap",} 3.03463416E8
jvm_memory_bytes_used{area="nonheap",} 3.15297536E8
# HELP jvm_memory_bytes_committed Committed (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_committed gauge
jvm_memory_bytes_committed{area="heap",} 5.22715136E8
jvm_memory_bytes_committed{area="nonheap",} 3.38362368E8
# HELP jvm_memory_bytes_max Max (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_max gauge
jvm_memory_bytes_max{area="heap",} 5.22715136E8
jvm_memory_bytes_max{area="nonheap",} -1.0
# HELP jvm_memory_bytes_init Initial bytes of a given JVM memory area.
# TYPE jvm_memory_bytes_init gauge
jvm_memory_bytes_init{area="heap",} 1.34217728E8
jvm_memory_bytes_init{area="nonheap",} 2555904.0
# HELP jvm_memory_pool_bytes_used Used bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_used gauge
jvm_memory_pool_bytes_used{pool="Code Cache",} 1.05416704E8
jvm_memory_pool_bytes_used{pool="Metaspace",} 1.86808504E8
jvm_memory_pool_bytes_used{pool="Compressed Class Space",} 2.3072328E7
jvm_memory_pool_bytes_used{pool="PS Eden Space",} 3.0125192E7
jvm_memory_pool_bytes_used{pool="PS Survivor Space",} 779960.0
jvm_memory_pool_bytes_used{pool="PS Old Gen",} 2.72558264E8
# HELP jvm_memory_pool_bytes_committed Committed bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_committed gauge
jvm_memory_pool_bytes_committed{pool="Code Cache",} 1.06102784E8
jvm_memory_pool_bytes_committed{pool="Metaspace",} 2.04603392E8
jvm_memory_pool_bytes_committed{pool="Compressed Class Space",} 2.7656192E7
jvm_memory_pool_bytes_committed{pool="PS Eden Space",} 1.5204352E8
jvm_memory_pool_bytes_committed{pool="PS Survivor Space",} 1.2582912E7
jvm_memory_pool_bytes_committed{pool="PS Old Gen",} 3.58088704E8
# HELP jvm_memory_pool_bytes_max Max bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_max gauge
jvm_memory_pool_bytes_max{pool="Code Cache",} 2.5165824E8
jvm_memory_pool_bytes_max{pool="Metaspace",} -1.0
jvm_memory_pool_bytes_max{pool="Compressed Class Space",} 1.073741824E9
jvm_memory_pool_bytes_max{pool="PS Eden Space",} 1.53616384E8
jvm_memory_pool_bytes_max{pool="PS Survivor Space",} 1.2582912E7
jvm_memory_pool_bytes_max{pool="PS Old Gen",} 3.58088704E8
# HELP jvm_memory_pool_bytes_init Initial bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_init gauge
jvm_memory_pool_bytes_init{pool="Code Cache",} 2555904.0
jvm_memory_pool_bytes_init{pool="Metaspace",} 0.0
jvm_memory_pool_bytes_init{pool="Compressed Class Space",} 0.0
jvm_memory_pool_bytes_init{pool="PS Eden Space",} 3.407872E7
jvm_memory_pool_bytes_init{pool="PS Survivor Space",} 5242880.0
jvm_memory_pool_bytes_init{pool="PS Old Gen",} 8.9653248E7
# HELP jvm_buffer_pool_used_bytes Used bytes of a given JVM buffer pool.
# TYPE jvm_buffer_pool_used_bytes gauge
jvm_buffer_pool_used_bytes{pool="direct",} 81920.0
jvm_buffer_pool_used_bytes{pool="mapped",} 49997.0
# HELP jvm_buffer_pool_capacity_bytes Bytes capacity of a given JVM buffer pool.
# TYPE jvm_buffer_pool_capacity_bytes gauge
jvm_buffer_pool_capacity_bytes{pool="direct",} 81920.0
jvm_buffer_pool_capacity_bytes{pool="mapped",} 49997.0
# HELP jvm_buffer_pool_used_buffers Used buffers of a given JVM buffer pool.
# TYPE jvm_buffer_pool_used_buffers gauge
jvm_buffer_pool_used_buffers{pool="direct",} 10.0
jvm_buffer_pool_used_buffers{pool="mapped",} 3.0
# HELP confluence_cluster_panic_count Cluster Panic Count
# TYPE confluence_cluster_panic_count counter
confluence_cluster_panic_count 0.0
# HELP confluence_label_create_count Label Create Count
# TYPE confluence_label_create_count counter
# HELP confluence_label_remove_count Label Remove Count
# TYPE confluence_label_remove_count counter
# HELP confluence_label_add_count Label Add Count
# TYPE confluence_label_add_count counter
# HELP confluence_label_delete_count Label Delete Count
# TYPE confluence_label_delete_count counter
# HELP confluence_user_login_count User Login Count
# TYPE confluence_user_login_count counter
confluence_user_login_count{username="admin",ip="127.0.0.1",} 1.0
# HELP confluence_user_logout_count User Logout Count
# TYPE confluence_user_logout_count counter
# HELP confluence_request_duration_on_path Request duration on path
# TYPE confluence_request_duration_on_path histogram
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.05",} 0.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.075",} 0.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.1",} 0.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.25",} 0.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.5",} 0.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="0.75",} 1.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="1.0",} 1.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="2.5",} 1.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="5.0",} 1.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="7.5",} 1.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="10.0",} 1.0
confluence_request_duration_on_path_bucket{path="/fourohfour.action",le="+Inf",} 1.0
confluence_request_duration_on_path_count{path="/fourohfour.action",} 1.0
confluence_request_duration_on_path_sum{path="/fourohfour.action",} 0.586878739
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.025",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.05",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.075",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.1",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.25",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.5",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="0.75",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="1.0",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="2.5",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="5.0",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="7.5",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="10.0",} 1.0
confluence_request_duration_on_path_bucket{path="/homepage.action",le="+Inf",} 1.0
confluence_request_duration_on_path_count{path="/homepage.action",} 1.0
confluence_request_duration_on_path_sum{path="/homepage.action",} 0.020240457
confluence_request_duration_on_path_bucket{path="/s",le="0.005",} 14.0
confluence_request_duration_on_path_bucket{path="/s",le="0.01",} 57.0
confluence_request_duration_on_path_bucket{path="/s",le="0.025",} 89.0
confluence_request_duration_on_path_bucket{path="/s",le="0.05",} 104.0
confluence_request_duration_on_path_bucket{path="/s",le="0.075",} 107.0
confluence_request_duration_on_path_bucket{path="/s",le="0.1",} 108.0
confluence_request_duration_on_path_bucket{path="/s",le="0.25",} 111.0
confluence_request_duration_on_path_bucket{path="/s",le="0.5",} 115.0
confluence_request_duration_on_path_bucket{path="/s",le="0.75",} 119.0
confluence_request_duration_on_path_bucket{path="/s",le="1.0",} 119.0
confluence_request_duration_on_path_bucket{path="/s",le="2.5",} 124.0
confluence_request_duration_on_path_bucket{path="/s",le="5.0",} 131.0
confluence_request_duration_on_path_bucket{path="/s",le="7.5",} 133.0
confluence_request_duration_on_path_bucket{path="/s",le="10.0",} 133.0
confluence_request_duration_on_path_bucket{path="/s",le="+Inf",} 134.0
confluence_request_duration_on_path_count{path="/s",} 134.0
confluence_request_duration_on_path_sum{path="/s",} 62.02480350300003
confluence_request_duration_on_path_bucket{path="/admin",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/admin",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/admin",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/admin",le="0.05",} 0.0
confluence_request_duration_on_path_bucket{path="/admin",le="0.075",} 0.0
confluence_request_duration_on_path_bucket{path="/admin",le="0.1",} 0.0
confluence_request_duration_on_path_bucket{path="/admin",le="0.25",} 1.0
confluence_request_duration_on_path_bucket{path="/admin",le="0.5",} 1.0
confluence_request_duration_on_path_bucket{path="/admin",le="0.75",} 1.0
confluence_request_duration_on_path_bucket{path="/admin",le="1.0",} 1.0
confluence_request_duration_on_path_bucket{path="/admin",le="2.5",} 1.0
confluence_request_duration_on_path_bucket{path="/admin",le="5.0",} 1.0
confluence_request_duration_on_path_bucket{path="/admin",le="7.5",} 1.0
confluence_request_duration_on_path_bucket{path="/admin",le="10.0",} 1.0
confluence_request_duration_on_path_bucket{path="/admin",le="+Inf",} 1.0
confluence_request_duration_on_path_count{path="/admin",} 1.0
confluence_request_duration_on_path_sum{path="/admin",} 0.240376527
confluence_request_duration_on_path_bucket{path="/rest",le="0.005",} 7.0
confluence_request_duration_on_path_bucket{path="/rest",le="0.01",} 13.0
confluence_request_duration_on_path_bucket{path="/rest",le="0.025",} 17.0
confluence_request_duration_on_path_bucket{path="/rest",le="0.05",} 21.0
confluence_request_duration_on_path_bucket{path="/rest",le="0.075",} 23.0
confluence_request_duration_on_path_bucket{path="/rest",le="0.1",} 24.0
confluence_request_duration_on_path_bucket{path="/rest",le="0.25",} 24.0
confluence_request_duration_on_path_bucket{path="/rest",le="0.5",} 25.0
confluence_request_duration_on_path_bucket{path="/rest",le="0.75",} 25.0
confluence_request_duration_on_path_bucket{path="/rest",le="1.0",} 25.0
confluence_request_duration_on_path_bucket{path="/rest",le="2.5",} 32.0
confluence_request_duration_on_path_bucket{path="/rest",le="5.0",} 32.0
confluence_request_duration_on_path_bucket{path="/rest",le="7.5",} 32.0
confluence_request_duration_on_path_bucket{path="/rest",le="10.0",} 33.0
confluence_request_duration_on_path_bucket{path="/rest",le="+Inf",} 33.0
confluence_request_duration_on_path_count{path="/rest",} 33.0
confluence_request_duration_on_path_sum{path="/rest",} 21.942708290000002
confluence_request_duration_on_path_bucket{path="/styles",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/styles",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/styles",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/styles",le="0.05",} 2.0
confluence_request_duration_on_path_bucket{path="/styles",le="0.075",} 3.0
confluence_request_duration_on_path_bucket{path="/styles",le="0.1",} 3.0
confluence_request_duration_on_path_bucket{path="/styles",le="0.25",} 3.0
confluence_request_duration_on_path_bucket{path="/styles",le="0.5",} 3.0
confluence_request_duration_on_path_bucket{path="/styles",le="0.75",} 4.0
confluence_request_duration_on_path_bucket{path="/styles",le="1.0",} 4.0
confluence_request_duration_on_path_bucket{path="/styles",le="2.5",} 4.0
confluence_request_duration_on_path_bucket{path="/styles",le="5.0",} 4.0
confluence_request_duration_on_path_bucket{path="/styles",le="7.5",} 4.0
confluence_request_duration_on_path_bucket{path="/styles",le="10.0",} 4.0
confluence_request_duration_on_path_bucket{path="/styles",le="+Inf",} 4.0
confluence_request_duration_on_path_count{path="/styles",} 4.0
confluence_request_duration_on_path_sum{path="/styles",} 0.834763371
confluence_request_duration_on_path_bucket{path="/plugins",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/plugins",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/plugins",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/plugins",le="0.05",} 1.0
confluence_request_duration_on_path_bucket{path="/plugins",le="0.075",} 1.0
confluence_request_duration_on_path_bucket{path="/plugins",le="0.1",} 1.0
confluence_request_duration_on_path_bucket{path="/plugins",le="0.25",} 1.0
confluence_request_duration_on_path_bucket{path="/plugins",le="0.5",} 3.0
confluence_request_duration_on_path_bucket{path="/plugins",le="0.75",} 3.0
confluence_request_duration_on_path_bucket{path="/plugins",le="1.0",} 5.0
confluence_request_duration_on_path_bucket{path="/plugins",le="2.5",} 5.0
confluence_request_duration_on_path_bucket{path="/plugins",le="5.0",} 5.0
confluence_request_duration_on_path_bucket{path="/plugins",le="7.5",} 5.0
confluence_request_duration_on_path_bucket{path="/plugins",le="10.0",} 5.0
confluence_request_duration_on_path_bucket{path="/plugins",le="+Inf",} 5.0
confluence_request_duration_on_path_count{path="/plugins",} 5.0
confluence_request_duration_on_path_sum{path="/plugins",} 2.2934698800000004
confluence_request_duration_on_path_bucket{path="/",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/",le="0.05",} 0.0
confluence_request_duration_on_path_bucket{path="/",le="0.075",} 0.0
confluence_request_duration_on_path_bucket{path="/",le="0.1",} 0.0
confluence_request_duration_on_path_bucket{path="/",le="0.25",} 0.0
confluence_request_duration_on_path_bucket{path="/",le="0.5",} 1.0
confluence_request_duration_on_path_bucket{path="/",le="0.75",} 1.0
confluence_request_duration_on_path_bucket{path="/",le="1.0",} 1.0
confluence_request_duration_on_path_bucket{path="/",le="2.5",} 1.0
confluence_request_duration_on_path_bucket{path="/",le="5.0",} 1.0
confluence_request_duration_on_path_bucket{path="/",le="7.5",} 1.0
confluence_request_duration_on_path_bucket{path="/",le="10.0",} 1.0
confluence_request_duration_on_path_bucket{path="/",le="+Inf",} 1.0
confluence_request_duration_on_path_count{path="/",} 1.0
confluence_request_duration_on_path_sum{path="/",} 0.384564492
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.05",} 0.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.075",} 0.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.1",} 0.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.25",} 0.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.5",} 1.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="0.75",} 1.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="1.0",} 1.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="2.5",} 1.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="5.0",} 1.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="7.5",} 1.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="10.0",} 1.0
confluence_request_duration_on_path_bucket{path="/dologin.action",le="+Inf",} 1.0
confluence_request_duration_on_path_count{path="/dologin.action",} 1.0
confluence_request_duration_on_path_sum{path="/dologin.action",} 0.294809709
confluence_request_duration_on_path_bucket{path="/images",le="0.005",} 13.0
confluence_request_duration_on_path_bucket{path="/images",le="0.01",} 14.0
confluence_request_duration_on_path_bucket{path="/images",le="0.025",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="0.05",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="0.075",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="0.1",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="0.25",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="0.5",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="0.75",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="1.0",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="2.5",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="5.0",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="7.5",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="10.0",} 15.0
confluence_request_duration_on_path_bucket{path="/images",le="+Inf",} 15.0
confluence_request_duration_on_path_count{path="/images",} 15.0
confluence_request_duration_on_path_sum{path="/images",} 0.047968182000000005
confluence_request_duration_on_path_bucket{path="/index.action",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/index.action",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/index.action",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/index.action",le="0.05",} 0.0
confluence_request_duration_on_path_bucket{path="/index.action",le="0.075",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="0.1",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="0.25",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="0.5",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="0.75",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="1.0",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="2.5",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="5.0",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="7.5",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="10.0",} 1.0
confluence_request_duration_on_path_bucket{path="/index.action",le="+Inf",} 1.0
confluence_request_duration_on_path_count{path="/index.action",} 1.0
confluence_request_duration_on_path_sum{path="/index.action",} 0.06732756
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.05",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.075",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.1",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.25",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.5",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="0.75",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="1.0",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="2.5",} 0.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="5.0",} 1.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="7.5",} 1.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="10.0",} 1.0
confluence_request_duration_on_path_bucket{path="/dashboard.action",le="+Inf",} 1.0
confluence_request_duration_on_path_count{path="/dashboard.action",} 1.0
confluence_request_duration_on_path_sum{path="/dashboard.action",} 2.683470399
confluence_request_duration_on_path_bucket{path="/download",le="0.005",} 59.0
confluence_request_duration_on_path_bucket{path="/download",le="0.01",} 85.0
confluence_request_duration_on_path_bucket{path="/download",le="0.025",} 91.0
confluence_request_duration_on_path_bucket{path="/download",le="0.05",} 93.0
confluence_request_duration_on_path_bucket{path="/download",le="0.075",} 94.0
confluence_request_duration_on_path_bucket{path="/download",le="0.1",} 94.0
confluence_request_duration_on_path_bucket{path="/download",le="0.25",} 96.0
confluence_request_duration_on_path_bucket{path="/download",le="0.5",} 98.0
confluence_request_duration_on_path_bucket{path="/download",le="0.75",} 100.0
confluence_request_duration_on_path_bucket{path="/download",le="1.0",} 100.0
confluence_request_duration_on_path_bucket{path="/download",le="2.5",} 105.0
confluence_request_duration_on_path_bucket{path="/download",le="5.0",} 112.0
confluence_request_duration_on_path_bucket{path="/download",le="7.5",} 114.0
confluence_request_duration_on_path_bucket{path="/download",le="10.0",} 114.0
confluence_request_duration_on_path_bucket{path="/download",le="+Inf",} 115.0
confluence_request_duration_on_path_count{path="/download",} 115.0
confluence_request_duration_on_path_sum{path="/download",} 58.799881722999984
confluence_request_duration_on_path_bucket{path="/login.action",le="0.005",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="0.01",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="0.025",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="0.05",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="0.075",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="0.1",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="0.25",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="0.5",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="0.75",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="1.0",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="2.5",} 0.0
confluence_request_duration_on_path_bucket{path="/login.action",le="5.0",} 1.0
confluence_request_duration_on_path_bucket{path="/login.action",le="7.5",} 1.0
confluence_request_duration_on_path_bucket{path="/login.action",le="10.0",} 1.0
confluence_request_duration_on_path_bucket{path="/login.action",le="+Inf",} 1.0
confluence_request_duration_on_path_count{path="/login.action",} 1.0
confluence_request_duration_on_path_sum{path="/login.action",} 4.952918146
# HELP confluence_total_cluster_nodes_gauge Total Cluster Nodes Gauge
# TYPE confluence_total_cluster_nodes_gauge gauge
confluence_total_cluster_nodes_gauge 0.0
# HELP confluence_maintenance_expiry_days_gauge Maintenance Expiry Days Gauge
# TYPE confluence_maintenance_expiry_days_gauge gauge
confluence_maintenance_expiry_days_gauge 4.0
# HELP confluence_allowed_users_gauge Allowed Users Gauge
# TYPE confluence_allowed_users_gauge gauge
confluence_allowed_users_gauge 5.0
# HELP confluence_active_users_gauge Active Users Gauge
# TYPE confluence_active_users_gauge gauge
confluence_active_users_gauge 1.0
# HELP confluence_current_contents_gauge Current Contents Gauge
# TYPE confluence_current_contents_gauge gauge
confluence_current_contents_gauge 35.0
# HELP confluence_global_spaces_gauge Global Spaces Gauge
# TYPE confluence_global_spaces_gauge gauge
confluence_global_spaces_gauge 1.0
# HELP confluence_personal_spaces_gauge Personal Spaces Gauge
# TYPE confluence_personal_spaces_gauge gauge
confluence_personal_spaces_gauge 0.0
# HELP confluence_one_hour_active_users_gauge Users Login One Hour Ago Gauge
# TYPE confluence_one_hour_active_users_gauge gauge
confluence_one_hour_active_users_gauge 1.0
# HELP confluence_today_active_users_gauge Users Login Today Gauge
# TYPE confluence_today_active_users_gauge gauge
confluence_today_active_users_gauge 1.0
# HELP confluence_total_attachment_size_gauge Total Attachments Size Gauge
# TYPE confluence_total_attachment_size_gauge gauge
confluence_total_attachment_size_gauge 217263.0
# HELP confluence_pages_gauge Total Pages Gauge
# TYPE confluence_pages_gauge gauge
confluence_pages_gauge 10.0
# HELP confluence_blogposts_gauge Total BlogPosts Gauge
# TYPE confluence_blogposts_gauge gauge
confluence_blogposts_gauge 0.0
# HELP confluence_mail_queue_gauge Current Mail Queue Gauge
# TYPE confluence_mail_queue_gauge gauge
confluence_mail_queue_gauge 0.0
# HELP confluence_mail_queue_errors_gauge Current Mail Queue Errors Gauge
# TYPE confluence_mail_queue_errors_gauge gauge
confluence_mail_queue_errors_gauge 0.0
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 462.93
# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.527836102122E9
# HELP process_open_fds Number of open file descriptors.
# TYPE process_open_fds gauge
process_open_fds 543.0
# HELP process_max_fds Maximum number of open file descriptors.
# TYPE process_max_fds gauge
process_max_fds 1048576.0
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 4.60519424E9
# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 1.308229632E9
# HELP jvm_classes_loaded The number of classes that are currently loaded in the JVM
# TYPE jvm_classes_loaded gauge
jvm_classes_loaded 33500.0
# HELP jvm_classes_loaded_total The total number of classes that have been loaded since the JVM has started execution
# TYPE jvm_classes_loaded_total counter
jvm_classes_loaded_total 33740.0
# HELP jvm_classes_unloaded_total The total number of classes that have been unloaded since the JVM has started execution
# TYPE jvm_classes_unloaded_total counter
jvm_classes_unloaded_total 240.0
# HELP jvm_info JVM version info
# TYPE jvm_info gauge
jvm_info{version="1.8.0_171-b11",vendor="Oracle Corporation",runtime="Java(TM) SE Runtime Environment",} 1.0
```
### [Examples:](#examples)

1. JVM Threads
<center><img src="conf-prom-1.png"/></center>

2. Memory
<center><img src="conf-prom-2.png"/></center>

3. Login Count
<center><img src="conf-prom-3.png"/></center>

### [Grafana Dashboards:](#dashboards)

The official Grafana Dashboard is published here.