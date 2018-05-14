**测试环境http://114.67.76.75:7000**
### 监控展示
#### 监控图表，表头返回接口
* Url:/api/v1/monitor/data/\<string:category\>/\<string:host_key\>

** category，node，mysql，tomcat等

** host_key，实例的host_key
* Method:GET
* Httpbody:NULL
* Response:
{
    "data": [
        {
            "aggregation": "avg", 
            "category": "node", 
            "interval": "30s", 
            "name": "cpu_used", 
            "nick_name": "CPU\u4f7f\u7528\u7387", 
            "status": "success"
        }, 
        {
            "aggregation": "last", 
            "category": "node", 
            "interval": "30s", 
            "name": "memory_used_rate", 
            "nick_name": "\u5185\u5b58\u4f7f\u7528\u7387", 
            "status": "success"
        }, 
        {
            "aggregation": "last", 
            "category": "node", 
            "interval": "30s", 
            "name": "network_io", 
            "nick_name": "\u7f51\u5361\u63a5\u6536/\u53d1\u9001\u901f\u7387-eth0", 
            "status": "success"
        }, 
        {
            "aggregation": "last", 
            "category": "node", 
            "interval": "30s", 
            "name": "disk_io", 
            "nick_name": "\u786c\u76d8\u8bfb/\u5199\u541e\u5410\u91cf-vda", 
            "status": "success"
        }, 
        {
            "aggregation": "last", 
            "category": "node", 
            "interval": "30s", 
            "name": "disk_io", 
            "nick_name": "\u786c\u76d8\u8bfb/\u5199\u541e\u5410\u91cf-vdb", 
            "status": "success"
        }, 
        {
            "aggregation": "last", 
            "category": "node", 
            "interval": "30s", 
            "name": "disk_space", 
            "nick_name": "\u786c\u76d8\u4f7f\u7528\u7387-/dev/vda1", 
            "status": "success"
        }, 
        {
            "aggregation": "last", 
            "category": "node", 
            "interval": "30s", 
            "name": "disk_space", 
            "nick_name": "\u786c\u76d8\u4f7f\u7528\u7387-/dev/vdb", 
            "status": "success"
        }
    ], 
    "message": "undefine", 
    "status": "success"
}

aggregation，聚合方式

category，监控所属服务

interval，用户配置的抽取监控间隔

name，监控的后台名称

nick_name，前台展示的名称
* Response http code:200
* Validation:NULL