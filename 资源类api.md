**测试环境http://114.67.76.75:7000**
### 资源管理
#### 主机资源展示
* Url:/api/v1/node/list
* Method:GET
* Httpbody:NULL
* Response:
```json
{
    "data": [
        {
            "category": "node", 
            "cpu_physical": "1", 
            "cpu_process": "2", 
            "create_time": "2018-04-22 22:00:37", 
            "description": "unlabeled", 
            "disk_usage": "vda1:8202641408", 
            "key": "257aa4a4-4632-11e8-abe3-fa163ea5419d", 
            "memory_total": "8202641408", 
            "monitor_status": "running", 
            "name": "zhanggong", 
            "os_type": "linux", 
            "port": null, 
            "privateip": "192.168.0.32", 
            "project_id": "0", 
            "remark": "", 
            "alert_status": 1, 
            "update_time": "2018-05-17 20:44:07", 
            "user_id": "1"
        }, 
        {
            "category": "node", 
            "cpu_physical": "2", 
            "cpu_process": "4", 
            "create_time": "2018-04-22 22:02:20", 
            "description": "unlabeled", 
            "disk_usage": "vda1:32200720384,vdb:105554829312", 
            "key": "847aa4a4-4632-11e8-abe3-fa163ea5419d", 
            "memory_total": "16658059264", 
            "monitor_status": "running", 
            "name": "zhanggong", 
            "os_type": "linux", 
            "port": null, 
            "privateip": "192.168.0.92", 
            "project_id": "0", 
            "remark": "", 
            "alert_status": 1, 
            "update_time": "2018-05-17 20:44:07", 
            "user_id": "1"
        }
    ], 
    "message": "undefine", 
    "status": "success"
}
```
>  name: node自定义名称  
description: node自定义描述  
privateip: 内网IP地址  
os_type: 操作系统类型，非node资源为null  
monitor_status: 监控状态
cpu_physical: cpu物理核数，非node资源为null  
cpu_process: cpu核数，非node资源为null  
memory_total: 内存总数，非node资源为null  
disk_usage:硬盘空间，多个挂载分开展示，非node资源为null  
alert_status: 报警状态   
project_id: 所属项目id，不展示
remark: 备注，不展示  
user_id: host所属用户id，不展示  
host_key: host唯一键，不展示 
category: 服务类型
* Response http code:200
* Validation:NULL
#### mysql资源展示
* Url:/api/v1/mysql/list
* 其他同node
* Response：
```json
{
    "data": [
        {
            "category": "mysql", 
            "cpu_physical": null, 
            "cpu_process": null, 
            "create_time": "2018-06-07 15:52:04", 
            "description": "unlabeled", 
            "disk_usage": null, 
            "key": "mysql", 
            "memory_total": null, 
            "monitor_status": "running", 
            "name": "mysql", 
            "os_type": null, 
            "port": "3306", 
            "privateip": "192.168.0.92", 
            "project_id": null, 
            "remark": "", 
            "alert_status": 1, 
            "update_time": "2018-06-07 15:52:04", 
            "user_id": "1"
        }
    ], 
    "message": "undefine", 
    "status": "success"
}
```
#### nginx资源展示
* Url:/api/v1/nginx/list
* 其他同node
#### tomcat资源展示
* Url:/api/v1/tomcat/list
* 其他同node
#### 所有资源展示（用于右侧资源数量展示，以及配报警中资源展示）
* Url:/api/v1/resources/summary
* Method:GET
* Httpbody:NULL
* Response:
```json
{
    "data": [
        {
            "category": "node", 
            "count": "2", 
            "data": [
                {
                    "name": "zhanggong", 
                    "port": null, 
                    "privateip": "192.168.0.32"
                }, 
                {
                    "name": "zhanggong", 
                    "port": null, 
                    "privateip": "192.168.0.92"
                }
            ]
        }, 
        {
            "category": "mysql", 
            "count": "1", 
            "data": [
                {
                    "name": "mysql", 
                    "port": "3306", 
                    "privateip": "192.168.0.92"
                }
            ]
        }, 
        {
            "category": "tomcat", 
            "count": "1", 
            "data": [
                {
                    "name": "tomcat", 
                    "port": "8080", 
                    "privateip": "192.168.0.32"
                }
            ]
        }, 
        {
            "category": "nginx", 
            "count": "1", 
            "data": [
                {
                    "name": "nginx", 
                    "port": "80", 
                    "privateip": "192.168.0.32"
                }
            ]
        }
    ], 
    "message": "undefine", 
    "status": "success"
}
```
* Response http code:200
* Validation:NULL