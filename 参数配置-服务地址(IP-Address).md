+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%85%A5%E9%97%A8-%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B">快速开始</a>]  
+ 默认扫描本地网卡,并取首块!isSiteLocalAddress&&!isLoopbackAddress网卡对应的IP地址作为服务地址
	+ 通过修改参数配置指定匹配网卡模式(正则表达式)：
	```
		com.kepler.host.impl.ServerHost.pattern=正则表达式
	```
	+ 通过修改参数配置指定是否检查!isSiteLocalAddress&&!isLoopbackAddress：
	```
		com.kepler.host.impl.ServerHost.check=false
	```	
	`用于虚拟网卡`	