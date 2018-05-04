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
描述：创建报警规则，可以为某一个实例创建报警规则
请求方式：Post
URL:/api/v1/alert_rules
请求参数：
{
  "host_id": "127.0.0.1",
  "port": 9100,
  "service": "node",
  "monitor_items":  "memory_usage",
  "statistical_period": "5m",
  "compute_mode":  ">",
  "threshold_value": 80,
  "contact_groups":["group1","group2"],
  "notify_type":1 
}
名称	                类型	是否必须	描述
host_id                 String	是	exporter实例
port                    Int	必选	exporter端口
service	                String	必选	服务类型,node代表主机监控、mysql、nginx等
monitor_items	        String	必选	监控项
statistical_period	String	必选	统计周期
compute_mode	        String	必选	计算方式，只能为以下几种<=,<,>,>=,==,!=
contact_groups	        String	必选	报警规则通知的联系组，必须在控制台上已创建，为json array对应的string，例如 [“联系组1”,”联系组2”]
notify_type	        Int	必选	通知类型，为0是邮件，为1是邮件+短信

#### 删除报警规则
描述：删除一个报警规则
请求方式：Delete
URL:/api/v1/alert_rules/{alertrules_id}

#### 报警规则修改
描述：修改报警规则
请求方式：Put
URL:/api/v1/alert_rules/{alertrules_id}
请求参数：
{
 "action": {
  "method": "modify",
  "param":{
     "statistical_period": "5m",
     "compute_mode":  ">",
     "threshold_value": 80,
     "contact_groups":["group1","group2"],
     "notify_type":1 
      }
   }
}

#### 禁用报警规则
描述：禁用报警规则
请求方式：Put
URL:/api/v1/alert_rules/{alertrules_id}
请求参数：
{
 "action": {
  "method": "disable"
   }
}

#### 启用报警规则
描述：启用报警规则
请求方式：Put
URL:/api/v1/alert_rules/{alertrules_id}
请求参数：
{
 "action": {
  "method": "enable"，
  "param":{
     "silence_time": "2", //单位h >=1
      }
   }
}


#### 报警规则展示
描述：获取某个报警规则信息
请求方式：Get
URL:/api/v1/alert_rules/{alertrules_id}
请求参数：
Response：
{
  "updated": "2017-05-24T13:42:19+08:00",
  "created": "2017-05-23T15:44:34+08:00",  
  "host_id": "127.0.0.1",
  "port": 9100,
  "service": "node",
  "monitor_items":  "memory_usage,
  "statistical_period": "5m",
  "compute_mode":  ">",
  "threshold_value": 80,
  "contact_groups":["group1","group2"],
  "notify_type":1 ，
  "status": "running"
}

#### 历史报警展示
描述：获取报警历史信息
请求方式：Get
URL:/api/v1/alert/alert_history_list