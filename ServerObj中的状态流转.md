struct ServerDescriptor {  
    string settingState;  
    string presentState;  
};  

class ServerObj {  
    enum InternalServerState  
    {  
        Inactive,  
        Activating,  
        Active,  
        Deactivating,   
        Destroying,  
        Destroyed,  
        Loading,  
        Patching,  
        BatchPatching,  
        AddFilesing,  
    };  
InternalServerState _state;  
};  

1、Inactive
  关闭状态，默认状态  
  设置途径：  
  a. NodeServer在CommandStart启动失败  
  b. NodeServer在KeepAlive中检测到进程不存在
  c. NodeServer在CommandStop中成功停止进程  

2、Activating  
  正在启动中 
  设置途径： 
  a. NodeServer在CommandStart开始执行前设置    

3、Active  
  启动完成  
  设置途径：
  a. 由被启动的服务通知NodeServer设置  

4、Deactivating  
  正在关闭中  
  设置途径：
  a. 由NodeServer在CommandStop开始执行前设置  

5、Destroying  
  废弃  

6、Destroyed
  废弃  

7、Loading
  废弃  

8、Patching
  废弃

9、BatchPatching
  正在下载二进制文件  
  设置途径：  
  a. 由NodeServer在CommandPatch开始执行前设置

10、AddFilesing
  暂不清楚用途  