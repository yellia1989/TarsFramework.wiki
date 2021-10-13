NodeServer的作用是管理一台机器，主要工作：  
1、【数据上报】上报当前机器上的进程状态到RegistryServer  
 
2、【进程监控】接收当前机器上的进程的状态上报，根据需要启动或停止异常进程  
   2.1 NodeServer启动后从RegistryServer拉取所有部署在当前机器上的服务配置信息  

   参考资料：  
   [监控策略](https://tarscloud.github.io/TarsDocs/dev/tars-monitor.html)

3、【发布】接收AdminRegistryServer的指令部署新的进程  

4、CommanStart逻辑  
  a. 正在启动中的和已经启动的不能重复启动    
  b. 只有处于停止状态的才能启动     
  c. 设置ServerObj状态为Activating,_enabled=true,_patched=true  
  d. 启动成功更新pid，_started, _startTime  
  e. 启动失败pid=0,设置ServerObj状态为Inactive,_started=false  

5、CommandStop逻辑  
  a. 如果是NodeServer主动停止，则设置_enabled=true,之后也要主动start,CheckAlive逻辑不会自动拉起 
  b. 如果已经停止了则直接返回  
  c. 正在更新过程中不能停止 
  d. 先尝试调用adminObj进行停止，失败后直接kill -9  
  e. 停止成功后设置ServerObj状态为Inactive,_started=false  

6、CheckAlive逻辑  
  a. 通过向进程发送kill -0信号来判断进程是否存在  
  b. 对于正在启动的进程检查是否超过了规定阈值，超过了阈值则走CommandStop逻辑  
  c. 对于已经启动的进程检查是否超过了规定阈值，超过了阈值则走CommandStop逻辑  
  d. 对于已经停止的进程，如果_enabled=true,__loaded=true,_patched=true，并且没有触发启动次数阈值则走CommandStart逻辑  

7、CommandPatch逻辑  
  a. 从PatchServer下载要更新的包到临时目录  
  b. 备份之前的目录  
  c. 重命名临时目录  