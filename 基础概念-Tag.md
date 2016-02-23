`通过将服务按不同特性标记以支持特定调用`
+ 假定服务按用途划分为不标记(默认)，Tag A，Tag B
	+ 不标记Tag在请求将发送至所有不标记Tag的服务集群(也就是默认服务集群)
	+ 如果标记Tag=A则请求将发送至所有标记为Tag A的服务集群
	+ 如果标记Tag=B则请求将发送至所有标记为Tag B的服务集群
	+ 如果标记Tag=C，`由于Tag C所属服务集群不存在`则请求将发送至所有不标记Tag的服务集群(同不标记Tag)   
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag.png" width=80%"/>  
<br></br>
<br></br>
+ 传递性，当调用链路某一步被标记后，余下调用链路均会被指定Tag。@See[灰度发布]  
<br></br>
<br></br>
+ 场景举例
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%AE%89%E5%85%A8%E5%85%B3%E9%97%AD">安全关闭</a>]  
	虽然框架支持安全关闭，但某些情况下(如应用代码存在Bug)资源释放失败会导致难以预计的后果：
		+ 1，数据库连接顺利释放 
		+ 2，其他资源释放失败(比如存在Bug)
		+ 3，由于步骤2导致安全关闭无法顺利完成
		+ 4，后续更多请求进入服务但无法读取数据库导致服务异常  
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag_shutdown.png" width="100%"/> 
		+ 方案:
			+ 增加(切换)Tag，使原本应该命中至该服务的请求改而请求其他服务
			+ 观察@See[<a href="https://github.com/Kepler-Framework/Kepler-Admin">Kepler Admin</a>]直到一定时间内没有任何请求进入该服务
			+ Kill -9
	+ 灰度发布  
		+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-gray">示例下载</a>, 可用于对照以下流程  
	`考虑以下场景`  
		+ 1，Client调用@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-gray/server1">TestApp1</a>]接口
		+ 2，TestApp1接口的实现依赖于@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-gray/server2">TestApp2</a>]接口
		+ 3，TestApp2接口的实现依赖于@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-gray/server3">TestApp3</a>]接口   
	`假设TestApp3部署3台服务，如何进行灰度升级？`
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag_gray.png" width="100%"/> 
		+ 方案:  
			+ 1，更新Host1中TestApp3服务，并标记为Tag=gray
			+ 2，灰度Client流量，并将请求标记为Tag=gray。@See[<a href="">TagFilter</a>]
			+ 3，观察Client流量  
			+ 4，灰度Host2/3，重复步骤(2，3)
			+ 5，服务发布完毕    
			`当前状态为Client所有流量均标记为Tag=gray，TestApp3所有服务均标记为Tag=gray`  
			+ 6，关闭TestApp3所有服务标记(No Tag)
			+ 7，关闭Client灰度     