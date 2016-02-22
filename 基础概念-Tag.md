`通过将服务按不同特性进行标记以支持定调用`
+ 假定Service按用途划分为No Tag(Main)，Tag A，Tag B
	+ 请求不指定Tag时将定位到No Tag(Main)服务集群
	+ 请求若指定Tag=A时将定位到Tag A服务集群
	+ 请求若指定Tag=B时将定位到Tag B服务集群
	+ 请求若指定Tag=C时，`由于Tag所属集群不存在`依然使用No Tag(Main)集群
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag.png" width="80%"/> 
+ Tag场景举例
	+ 安全关闭

	+ 灰度发布
	+ 环境隔离