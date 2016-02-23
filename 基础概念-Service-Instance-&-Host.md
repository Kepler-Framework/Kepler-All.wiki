+ 首先回顾@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Service">基础概念:Service</a>]  
+ Service Instance    
`当接口实现通过Service将自身发布为服务，称其为一个服务实例或者Service Instance`
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/instance.png" width="100%"/>
+ Host  
`Host由IP : Port构成，表示搭载一组Service Instance并对外提供服务的网络进程`  
	+ Host可以包含多个Service Instance  
	`多服务共同发布`
	+ 物理主机可以启动多个Host  
	`单机多进程`
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/host.png" width="100%"/>