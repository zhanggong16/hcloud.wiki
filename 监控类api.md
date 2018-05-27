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
	"data": [{
			"aggregation": "avg",
			"category": "node",
			"interval": "15",
			"name": "cpu_used",
			"nick_name": "CPU使用率",
			"query": "exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway'",
			"status": "success",
			"sub_name": "",
			"unit": "%"
		},
		{
			"aggregation": "last",
			"category": "node",
			"interval": "15",
			"name": "memory_used_rate",
			"nick_name": "内存使用率",
			"query": "exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway'",
			"status": "success",
			"sub_name": "",
			"unit": "%"
		},
		{
			"aggregation": "last",
			"category": "node",
			"interval": "15",
			"name": "network_io",
			"nick_name": "网卡接收/发送速率",
			"query": "exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway',device='eth0'",
			"status": "success",
			"sub_name": "eth0",
			"unit": "KB"
		},
		{
			"aggregation": "last",
			"category": "node",
			"interval": "15",
			"name": "disk_io",
			"nick_name": "硬盘读/写吞吐量",
			"query": "exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway',device='vda'",
			"status": "success",
			"sub_name": "vda",
			"unit": "KB"
		},
		{
			"aggregation": "last",
			"category": "node",
			"interval": "15",
			"name": "disk_io",
			"nick_name": "硬盘读/写吞吐量",
			"query": "exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway',device='vdb'",
			"status": "success",
			"sub_name": "vdb",
			"unit": "KB"
		},
		{
			"aggregation": "last",
			"category": "node",
			"interval": "15",
			"name": "disk_space",
			"nick_name": "硬盘使用率",
			"query": "exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',fstype='xfs',instance='114.67.76.108:9091',job='gateway',mountpoint='/',device='/dev/vda1'",
			"status": "success",
			"sub_name": "/",
			"unit": "%"
		},
		{
			"aggregation": "last",
			"category": "node",
			"interval": "15",
			"name": "disk_space",
			"nick_name": "硬盘使用率",
			"query": "exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',fstype='ext4',instance='114.67.76.108:9091',job='gateway',mountpoint='/data',device='/dev/vdb'",
			"status": "success",
			"sub_name": "/data",
			"unit": "%"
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

query，查询的公式

status，获取数据状态

sub_name，子名称

unit，单位

* Response http code:200
* Validation:NULL

#### 监控图表，具体数据返回，需要上面title接口的返回数据
* Url:/api/v1/monitor/detail_data/<string:category>/<string:key>

后面还有一些过滤条件，这些条件都是根据上面接口获取的，都是必填的
?name={name}&query={query}&start={起始时间戳}&end={结束时间戳}&interval={interval}

举例：

cpu_used: /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=cpu_used&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway'&start=1526346000&end=1526347000&interval=15

memory_used_rate: /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=memory_used_rate&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway'&start=1526346000&end=1526347000&interval=15

network_io: /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=network_io&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway',device='eth0'&start=1526346000&end=1526347000&interval=15

disk_io: /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=disk_io&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway',device='vdb'&start=1526346000&end=1526347000&interval=15

disk_space: /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=disk_space&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',fstype='xfs',instance='114.67.76.108:9091',job='gateway',mountpoint='/',device='/dev/vda1'&start=1526346000&end=1526347000&interval=15

* Method:GET
* Httpbody:NULL
* Response:
{
    "data": {
        "axias": [
            1526374800, 
            1526374815, 
            1526374830, 
            1526374845, 
            1526374860, 
            1526374875, 
            1526374890, 
            1526374905, 
            1526374920, 
            1526374935, 
            1526374950, 
            1526374965, 
            1526374980, 
            1526374995, 
            1526375010, 
            1526375025, 
            1526375040, 
            1526375055, 
            1526375070, 
            1526375085, 
            1526375100, 
            1526375115, 
            1526375130, 
            1526375145, 
            1526375160, 
            1526375175, 
            1526375190, 
            1526375205, 
            1526375220, 
            1526375235, 
            1526375250, 
            1526375265, 
            1526375280, 
            1526375295, 
            1526375310, 
            1526375325, 
            1526375340, 
            1526375355, 
            1526375370, 
            1526375385, 
            1526375400, 
            1526375415, 
            1526375430, 
            1526375445, 
            1526375460, 
            1526375475, 
            1526375490, 
            1526375505, 
            1526375520, 
            1526375535, 
            1526375550, 
            1526375565, 
            1526375580, 
            1526375595, 
            1526375610, 
            1526375625, 
            1526375640, 
            1526375655, 
            1526375670, 
            1526375685, 
            1526375700, 
            1526375715, 
            1526375730, 
            1526375745, 
            1526375760, 
            1526375775, 
            1526375790
        ], 
        "data": [
            {
                "data": [
                    "3.77", 
                    "3.75", 
                    "3.75", 
                    "3.92", 
                    "3.92", 
                    "3.73", 
                    "3.73", 
                    "3.77", 
                    "3.77", 
                    "3.80", 
                    "3.80", 
                    "3.78", 
                    "3.78", 
                    "3.80", 
                    "3.80", 
                    "3.70", 
                    "3.70", 
                    "3.79", 
                    "3.79", 
                    "3.81", 
                    "3.81", 
                    "3.80", 
                    "3.80", 
                    "3.70", 
                    "3.70", 
                    "3.79", 
                    "3.79", 
                    "3.82", 
                    "3.82", 
                    "3.80", 
                    "3.80", 
                    "3.75", 
                    "3.75", 
                    "3.79", 
                    "3.79", 
                    "3.82", 
                    "3.82", 
                    "3.82", 
                    "3.82", 
                    "3.70", 
                    "3.70", 
                    "3.79", 
                    "3.79", 
                    "3.86", 
                    "3.86", 
                    "3.81", 
                    "3.81", 
                    "3.84", 
                    "3.84", 
                    "3.82", 
                    "3.82", 
                    "3.92", 
                    "3.92", 
                    "3.80", 
                    "3.80", 
                    "3.70", 
                    "3.70", 
                    "3.79", 
                    "3.79", 
                    "3.82", 
                    "3.82", 
                    "3.80", 
                    "3.80", 
                    "3.70", 
                    "3.70", 
                    "3.80", 
                    "3.80"
                ], 
                "name": "out"
            }, 
            {
                "data": [
                    "0.93", 
                    "0.94", 
                    "0.94", 
                    "0.99", 
                    "0.99", 
                    "0.91", 
                    "0.91", 
                    "0.94", 
                    "0.94", 
                    "0.96", 
                    "0.96", 
                    "0.91", 
                    "0.91", 
                    "0.96", 
                    "0.96", 
                    "0.88", 
                    "0.88", 
                    "0.95", 
                    "0.95", 
                    "0.92", 
                    "0.92", 
                    "0.96", 
                    "0.96", 
                    "0.89", 
                    "0.89", 
                    "0.94", 
                    "0.94", 
                    "0.95", 
                    "0.95", 
                    "0.97", 
                    "0.97", 
                    "0.93", 
                    "0.93", 
                    "0.94", 
                    "0.94", 
                    "0.91", 
                    "0.91", 
                    "0.98", 
                    "0.98", 
                    "0.86", 
                    "0.86", 
                    "0.94", 
                    "0.94", 
                    "0.95", 
                    "0.95", 
                    "0.97", 
                    "0.97", 
                    "1.01", 
                    "1.01", 
                    "0.99", 
                    "0.99", 
                    "1.00", 
                    "1.00", 
                    "0.97", 
                    "0.97", 
                    "0.90", 
                    "0.90", 
                    "0.94", 
                    "0.94", 
                    "0.95", 
                    "0.95", 
                    "0.95", 
                    "0.95", 
                    "0.88", 
                    "0.88", 
                    "0.93", 
                    "0.93"
                ], 
                "name": "in"
            }
        ]
    }, 
    "status": "success"
}