**测试环境http://114.67.76.75:7000**
### 资源管理
#### 主机资源展示
* Url:/api/v1/hostlist
* Method:GET
* Httpbody:NULL
* Response:{u'status': u'success', u'message': u'undefine', u'data': [{u'disk_usage': u'vda1:8202641408', u'host_key': u'257aa4a4-4632-11e8-abe3-fa163ea5419d', u'project_id': u'0', u'user_id': u'1', u'description': u'unlabeled', u'monitor_status': u'running', u'remark': u'', u'cpu_physical': u'1', u'memory_total': u'8202641408', u'name': u'', u'update_time': u'2018-04-22 22:00:37', u'state': u'online', u'create_time': u'2018-04-22 22:00:37', u'os_type': u'linux', u'privateip': u'192.168.0.32', u'cpu_process': u'2'}, {u'disk_usage': u'vda1:32200720384,vdb:105554829312', u'host_key': u'847aa4a4-4632-11e8-abe3-fa163ea5419d', u'project_id': u'0', u'user_id': u'1', u'description': u'unlabeled', u'monitor_status': u'running', u'remark': u'', u'cpu_physical': u'2', u'memory_total': u'16658059264', u'name': u'', u'update_time': u'2018-04-22 22:02:20', u'state': u'online', u'create_time': u'2018-04-22 22:02:20', u'os_type': u'linux', u'privateip': u'192.168.0.92', u'cpu_process': u'4'}]}

name:host自定义名称  
description:host自定义描述  
privateip:内网IP地址  
os_type:操作系统类型  
monitor_status:监控状态  
cpu_physical:cpu物理核数  
cpu_process:cpu核数  
memory_total:内存总数  
disk_usage:硬盘空间，多个挂载分开展示  
state:host类型，不展示   
project_id:所属项目id，不展示
remark:备注，不展示  
user_id:host所属用户id，不展示  
host_key:host唯一键，不展示  
* Response http code:200
* Validation:NULL



### 报警管理
#### 报警规则添加

#### 报警规则修改

#### 报警规则展示

#### 历史报警展示