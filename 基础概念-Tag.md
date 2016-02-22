`通过将服务按不同特性进行标记以支持定调用`
+ 假定服务按用途划分为No Tag(Main)，Tag A，Tag B
	+ 请求不指定Tag时将定位到No Tag(Main)服务集群
	+ 请求若指定Tag=A时将定位到Tag A服务集群
	+ 请求若指定Tag=B时将定位到Tag B服务集群
	+ 请求若指定Tag=C时，`由于Tag所属集群不存在`依然使用No Tag(Main)集群
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag.png" width="80%"/> 
+ 场景举例
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%AE%89%E5%85%A8%E5%85%B3%E9%97%AD">安全关闭</a>]  
	虽然框架支持安全关闭，但某些情况下(如服务代码存在Bug)导致某些资源无法完全释放
	+ 灰度发布
	+ 环境隔离