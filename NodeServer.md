NodeServer的作用是管理一台机器，主要工作：  
1、上报当前机器上的进程状态到RegistryServer 【数据上报】
2、接收当前机器上的进程的状态上报，根据需要启动或停止异常进程 【进程监控】
3、接收AdminRegistryServer的指令部署新的进程 【发布】