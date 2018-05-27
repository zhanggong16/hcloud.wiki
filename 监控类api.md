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
查询 | url
---|---
cpu_used | /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=cpu_used&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway'&start=1526346000&end=1526347000&interval=15
memory_used_rate | /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=memory_used_rate&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway'&start=1526346000&end=1526347000&interval=15
network_io | /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=network_io&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway',device='eth0'&start=1526346000&end=1526347000&interval=15
disk_io | /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=disk_io&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',instance='114.67.76.108:9091',job='gateway',device='vdb'&start=1526346000&end=1526347000&interval=15
disk_space | /api/v1/monitor/detail_data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d?name=disk_space&query=exported_instance='192.168.0.92:9100',group='gateway',exported_job='node_group',fstype='xfs',instance='114.67.76.108:9091',job='gateway',mountpoint='/',device='/dev/vda1'&start=1526346000&end=1526347000&interval=15



* Method:GET
* Httpbody:NULL
* Response:
