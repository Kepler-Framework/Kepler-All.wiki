+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%85%A5%E9%97%A8-%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B">快速开始</a>]  
+ 服务发布后会当前目录创建`kelper_{进程号}.pid`文件并在关闭后删除。@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%AE%89%E5%85%A8%E5%85%B3%E9%97%AD">安全关闭</a>]  
+ 通过以下参数配置修改创建文件的前缀名称：
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/pid">示例下载</a>], 可用于对照以下流程  
	```
		com.kepler.main.impl.StartPID.file=pid
	```
+ 如果使用@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%9E%84%E5%BB%BA-%E6%89%93%E5%8C%85%E4%B8%8E%E9%83%A8%E7%BD%B2">部署脚本</a>]则@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-ServerID(SID)">SID</a>]生成策略将与路径相关  
	+ 通过以下参数配置禁止相同目录重复发布：
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/pid-conflict">示例下载</a>], 可用于对照以下流程  
	```
		com.kepler.main.impl.StartPID.conflict=true
	```
+ 如果当前进程非@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Service-Instance-&-Host">Host</a>]进程(比如没有任何服务的纯Client端)，则不会产生PID文件     
+ 通过以下参数配置修改创建文件的前缀名称：
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/pid">示例下载</a>], 可用于对照以下流程  
	```
		com.kepler.main.impl.StartPID.file=pid
	```