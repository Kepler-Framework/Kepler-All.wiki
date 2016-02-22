`通过将服务按不同特性进行标记以支持定调用`
+ 假定Service A按用途划分为No Tag(Main)，Tag A，Tag B
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag.png" width="80%"/> 
	+ 请求不指定Tag时将定位到No Tag(Main)服务集群
	+ 请求若指定Tag=A时将定位到Tag A服务集群
	+ 请求若指定Tag=B时将定位到Tag B服务集群
	+ 请求若指定Tag=C时，`由于Tag所属集群不存在依然会使用No Tag(Main)集群`