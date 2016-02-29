+ 准备工程或@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%9E%84%E5%BB%BA-Kepler-Maven%E5%88%9B%E5%BB%BA%E5%B7%A5%E7%A8%8B">Kepler Maven</a>]创建工程      
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/debug_init.png" width="70%"/>    
<br></br>
+ 启动工程(exec:java)
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/debug-init">示例下载</a>], 可用于对照以下流程  
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/debug_exec_java.png" width="100%"/>
	+ -Dexec.mainClass=com.kepler.main.impl.Start  
	`内置服务器(Netty)的启动入口`
	+ -Dcom.kepler.main.impl.start.xml=kepler-service.xml  
	`服务启动配置`	
		+ (可选的)在@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/debug-init/src/main/java/kepler.conf">kepler.conf</a>]中指定服务启动配置  
		```
			...
			com.kepler.main.impl.start.xml=kepler-service.xml
			...
		```
		`则启动时无需再指定-Dcom.kepler.main.impl.start.xml`
	+ 频繁调试场景需要结合`mvn clean package exec:java`组合使用
