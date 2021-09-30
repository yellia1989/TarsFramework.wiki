NodeServer的作用是管理一台机器，主要工作：  
1、【数据上报】上报当前机器上的进程状态到RegistryServer  
 
2、【进程监控】接收当前机器上的进程的状态上报，根据需要启动或停止异常进程  
   2.1 NodeServer启动后从RegistryServer拉取所有部署在当前机器上的服务配置信息  

   参考资料：  
   [监控策略](https://tarscloud.github.io/TarsDocs/dev/tars-monitor.html)

3、【发布】接收AdminRegistryServer的指令部署新的进程   