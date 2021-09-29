NodeServer的作用是管理一台机器，主要工作：  
1、【数据上报】上报当前机器上的进程状态到RegistryServer  
 
2、【进程监控】接收当前机器上的进程的状态上报，根据需要启动或停止异常进程  
 
3、【发布】接收AdminRegistryServer的指令部署新的进程   