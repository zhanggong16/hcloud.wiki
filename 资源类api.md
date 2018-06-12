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
            "state": "online", 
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
            "state": "online", 
            "update_time": "2018-05-17 20:44:07", 
            "user_id": "1"
        }
    ], 
    "message": "undefine", 
    "status": "success"
}
```
** name:node自定义名称  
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