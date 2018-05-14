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
### 报警管理
#### 报警规则添加
描述：创建报警规则，可以为某一个实例创建报警规则
请求方式：Post
URL:/api/v1/monitor/data/\<string:category\>/\<string:host_key\>

http://localhost:5000/api/v1/monitor/data/node/847aa4a4-4632-11e8-abe3-fa163ea5419d
请求参数：
{
  "host_id": "127.0.0.1", // 实例
  "service": "node",	// 服务类型
  "rules": [	// 规则列表
    {
      "monitor_items": "memory_usage",
      "statistical_period": "5m",
      "compute_mode": ">",
      "threshold_value": 80
    },
    {
      "monitor_items": "memory_usage",
      "statistical_period": "5m",
      "compute_mode": ">",
      "threshold_value": 80
    }
  ],
  "contact_groups": [  //告警接收人列表
    "group1",
    "group2"
  ],
  "notify_type": [	//告警方式 0-email 1-短信
    0,
    1
  ]
}
名称	                类型	是否必须	描述
host_id                 String	是	exporter实例
port                    Int	必选	exporter端口
service	                String	必选	服务类型,node代表主机监控、mysql、nginx等
monitor_items	        String	必选	监控项
statistical_period	String	必选	统计周期
compute_mode	        String	必选	计算方式，只能为以下几种<=,<,>,>=,==,!=
contact_groups	        String	必选	报警规则通知的联系组，必须在控制台上已创建，为json array对应的string，例如 [“联系组1”,”联系组2”]
notify_type	        Int	必选	通知类型，0是邮件，1是短信 2是邮件加短信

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
     "contact_groups": "group1,group2",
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
  "method": "disable",
  "param":{
     "silence_time": "2" //单位h >=1
      }
   }
}

#### 启用报警规则
描述：启用报警规则
请求方式：Put
URL:/api/v1/alert_rules/{alertrules_id}
请求参数：
{
 "action": {
  "method": "enable"
   }
}


#### 单个报警规则展示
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

#### 报警规则列表展示
描述：获取报警规则列表信息
请求方式：Get
URL:/api/v1/alert_rules_list
请求参数：
Response：
{u'status': u'success', u'message': u'undefine', u'data': [{u'status': u'0', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-04-09 14:38:44', u'service': u'node', u'alert_rules_id': u'a68df93c-3bc0-11e8-a9e5-fa163ea5419d', u'contact_groups': u'', u'compute_mode': u'>', u'port': u'3306', u'statistical_approach': u'max', u'create_time': u'2018-04-09 14:38:44', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'2', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-03 16:02:19', u'service': u'node', u'alert_rules_id': u'4d20fc14-4ea8-11e8-9f52-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-03 16:02:19', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'2', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-03 16:04:29', u'service': u'node', u'alert_rules_id': u'9a1b4d1c-4ea8-11e8-9d4a-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-03 16:04:28', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'2', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-03 16:08:51', u'service': u'node', u'alert_rules_id': u'2dbffcde-4ea9-11e8-80be-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-03 16:08:35', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'2', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-03 16:26:15', u'service': u'node', u'alert_rules_id': u'9af6382a-4eab-11e8-9b3a-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-03 16:25:58', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'2', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-03 18:20:42', u'service': u'node', u'alert_rules_id': u'a1d19936-4ebb-11e8-ae5f-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-03 18:20:41', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'2', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-03 18:22:53', u'service': u'node', u'alert_rules_id': u'efb0a3ea-4ebb-11e8-9773-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-03 18:22:52', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'2', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-03 18:27:53', u'service': u'node', u'alert_rules_id': u'a2a1b8e0-4ebc-11e8-94d5-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-03 18:27:52', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'1', u'statistical_period': u'5s', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-04 09:53:48', u'service': u'node', u'alert_rules_id': u'f1a8a986-4f3d-11e8-81e4-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-04 09:53:30', u'silence_time': u'0', u'host_id': u'114.67.76.75', u'notify_type': u'0', u'threshold_value': u'1'}, {u'status': u'1', u'statistical_period': u'5m', u'monitor_items': u'memory_usage', u'update_time': u'2018-05-04 18:00:33', u'service': u'node', u'alert_rules_id': u'dea9afb4-4f43-11e8-8430-fa163ea5419d', u'contact_groups': u'machao', u'compute_mode': u'>', u'port': u'9100', u'statistical_approach': u'max', u'create_time': u'2018-05-04 10:35:55', u'silence_time': u'0', u'host_id': u'192.168.0.92', u'notify_type': u'1', u'threshold_value': u'1'}]}
#### 历史报警展示
描述：获取报警历史信息
请求方式：Get
URL:/api/v1/alert/alert
Response：
{u'status': u'success', u'message': u'undefine', u'data': [{u'status': u'0', u'monitor_items': u'memory_usage', u'service': u'node', u'alert_rules_id': u'a68df93c-3bc0-11e8-a9e5-fa163ea5419d', u'contact_groups': u'', u'port': u'9100', u'state': u'firing', u'alert_time': u'2018-05-02 17:28:08', u'current_value': u'4.534909', u'host_id': u'192.168.0.32', u'last_time': u'0'}]}

相关表结构：
1.报警规则

CREATE TABLE `alert_rules` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `alert_rules_id` varchar(50) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '报警规则ID，自动生成',
  `host_id` varchar(50) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '主机地址',
  `port` smallint(5) NOT NULL DEFAULT '3306' COMMENT '实例端口',
  `service` varchar(10) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '监控服务类型，host，mysql等',
  `monitor_items` varchar(50) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '监控项',
  `statistical_period` varchar(10) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '统计周期',
  `statistical_approach` varchar(50) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '统计方法',
  `compute_mode` varchar(10) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '计算方式',
  `threshold_value` int(4) NOT NULL DEFAULT '0' COMMENT '阈值',
  `silence_time` int(4) NOT NULL DEFAULT '0' COMMENT '沉默周期',
  `contact_groups` varchar(256) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '联系组',
  `notify_type` tinyint(1) NOT NULL DEFAULT '0' COMMENT '0 邮件, 1 邮件和短信',
  `status` tinyint(1) NOT NULL DEFAULT '0' COMMENT '0 running, 1 completed, 2 error',
  `deleted` tinyint(1) DEFAULT '0' COMMENT '0未被删除, 1被删除',
  `deleted_time` datetime DEFAULT NULL,
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
  PRIMARY KEY (`id`),
  KEY `idx_host_id_service` (`host_id`,`service`)
) ENGINE=InnoDB AUTO_INCREMENT=101 DEFAULT CHARSET=utf8 COLLATE=utf8_bin

2.报警历史
 CREATE TABLE `alert_history` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `alert_rules_id` varchar(50) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '报警规则ID，自动生成',
  `monitor_items` varchar(50) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '监控项',
  `host_id` varchar(50) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '主机唯一ID，自动生成',
  `port` smallint(5) NOT NULL DEFAULT '3306' COMMENT '实例端口',
  `service` varchar(10) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '监控服务类型，host，mysql等',
  `alert_time` datetime DEFAULT NULL COMMENT '发生报警的时间',
  `current_value` decimal(15,6) NOT NULL DEFAULT '0.000000' COMMENT '报警当前值',
  `last_time` int(4) NOT NULL DEFAULT '0' COMMENT '报警持续时间',
  `state` varchar(10) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '报警规则状态',
  `contact_groups` varchar(256) COLLATE utf8_bin NOT NULL DEFAULT '' COMMENT '联系组',
  `status` tinyint(1) NOT NULL DEFAULT '0' COMMENT '通知发送状态，0为已通知用户，1为不在生效期未通知，2为处于报警沉默期未通知',
  PRIMARY KEY (`id`),
  KEY `idx_host_id_service` (`host_id`,`service`)
) ENGINE=InnoDB AUTO_INCREMENT=10369 DEFAULT CHARSET=utf8 COLLATE=utf8_bin