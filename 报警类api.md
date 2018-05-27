**测试环境http://114.67.76.75:7000**
### 报警管理
#### 报警规则添加
描述：创建报警规则，可以为某一个实例创建报警规则
请求方式：Post
URL:/api/v1/alert_rules

请求参数：
```json
{
  "id": "127.0.0.1",
  "service": "node",
  "name": "temp1",
  "rules": [
    {
      "monitor_items": "cpu_usage",
      "compute_mode": ">",
      "threshold_value": 80
    },
    {
      "monitor_items": "memory_usage",
      "compute_mode": ">",
      "threshold_value": 80
    }
  ],
  "contact_groups": [
    "group1",
    "group2"
  ],
  "notify_type": [
    "0",
    "1"
  ]
}
```
*  名称	                   类型	        是否必须	描述
*  id                      String	是	exporter实例
*  service	           String	必选	服务类型,node代表主机监控、mysql、nginx等
*  monitor_items	   String	必选	监控项
*  compute_mode	           String	必选	计算方式，只能为以下几种<=,<,>,>=,==,!=
*  contact_groups	   String	必选	报警规则通知的联系组，必须在控制台上已创建，为json array对应的string，例如 [“联系组1”,”联系组2”]
*  notify_type	           Int	        必选	通知类型，0是邮件，1是短信 2是邮件加短信

#### 删除报警规则（废除）
描述：删除一个报警规则
请求方式：Delete
URL:/api/v1/alert_rules/{alertrules_id}

#### 报警规则修改
描述：修改报警规则
请求方式：Put
URL:/api/v1/alert_rules
请求参数：
```json
{
  "id": "127.0.0.1",
  "service": "node",
  "name": "temp1",
  "rules": [
    {
      "silence": 0,
      "monitor_items": "memory_usage",
      "compute_mode": ">",
      "threshold_value": 80
    },
    {
      "silence": 0,
      "monitor_items": "memory_usage",
      "compute_mode": ">",
      "threshold_value": 80
    },
 ],
  "contact_groups": [
    "group1",
    "group2"
  ],
  "notify_type": [
    "0",
    "1"
  ]
}
```
*  名称	                   类型	        是否必须	描述
*  id                      String	是	exporter实例
*  service	           String	必选	服务类型,node代表主机监控、mysql、nginx等
*  silence                 int          必须     0 修改 1 禁用 2 启用
*  monitor_items	   String	必选	监控项
*  compute_mode	           String	必选	计算方式，只能为以下几种<=,<,>,>=,==,!=
*  contact_groups	   String	必选	报警规则通知的联系组，必须在控制台上已创建，为json array对应的string，例如 [“联系组1”,”联系组2”]
*  notify_type	           Int	        必选	通知类型，0是邮件，1是短信 2是邮件加短信

#### 禁用报警规则(废除)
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

#### 启用报警规则（废除）
描述：启用报警规则
请求方式：Put
URL:/api/v1/alert_rules/{alertrules_id}
请求参数：
{
 "action": {
  "method": "enable"
   }
}


#### 单个报警规则展示(废除)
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

#### 某个服务的报警规则列表展示
描述：获取某个服务的报警规则列表信息
请求方式：Get
URL:/api/v1/alert_rules/service/{service_name}
请求参数：
Response：
```json
{
  "service": "node",
  "names":[
    {
      "name": "temp1",
      "rules": [
      {
        "monitor_items": "memory_usage",
        "compute_mode": ">",
        "threshold_value": 80
      },
      {
        "monitor_items": "memory_usage",
        "compute_mode": ">",
        "threshold_value": 80
      }
    ]
   },
   {
      "name": "temp2",
      "rules": [
      {
        "monitor_items": "memory_usage",
        "compute_mode": ">",
        "threshold_value": 80
      },
      {
        "monitor_items": "memory_usage",
        "compute_mode": ">",
        "threshold_value": 80
      }
    ]
   }
]
}
```
#### 所有服务的报警规则列表展示
描述：获取所有服务的报警规则列表信息
请求方式：Get
URL:/api/v1/alert_rules_list
请求参数：
Response：
```json
{
  "services": [
    {
      "service": "node",
      "name": "temp1",
      "rules": [
        {
          "monitor_items": "memory_usage",
          "compute_mode": ">",
          "threshold_value": 80
        },
        {
          "monitor_items": "memory_usage",
          "compute_mode": ">",
          "threshold_value": 80
        }
      ] 
     },
   {
      "service": "mysql",
      "name": "temp2",
      "rules": [
        {
          "monitor_items": "memory_usage",
          "compute_mode": ">",
          "threshold_value": 80
        },
        {
          "monitor_items": "memory_usage",
          "compute_mode": ">",
          "threshold_value": 80
        }
      ]
    }
  ]
}
```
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