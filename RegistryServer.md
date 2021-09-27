RegistryServer是整个框架的核心，它的主要功能是：  

1、服务查找(类似dns)  
   框架内部功能的发布都是以服务(service)的名义注册到RegistryServer上来，因此RegistryServer知道哪个service运行在哪个ip的哪个port上。