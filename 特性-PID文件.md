+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%85%A5%E9%97%A8-%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B">快速开始</a>]  
+ 服务发布后会当前目录创建`kelper_{进程号}.pid`文件以支持@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%AE%89%E5%85%A8%E5%85%B3%E9%97%AD">安全关闭</a>]  
+ 通过以下参数配置修改创建文件的前缀名称：
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/pid">示例下载</a>], 可用于对照以下流程  
	```
		com.kepler.main.impl.StartPID.file=pid
	```
