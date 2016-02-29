+ 作用   
`通过将服务按不同特性标记以支持特定调用`
	+ 假定服务按用途划分为`不标记(默认)`，`Tag A`，`Tag B`
		+ 如果请求不标记Tag，将发送至所有不标记Tag的服务集群(也就是默认服务集群)
		+ 如果请求标记Tag=A，将发送至所有标记为Tag A的服务集群
		+ 如果请求标记Tag=B，将发送至所有标记为Tag B的服务集群
		+ 如果请求标记Tag=C，`由于Tag C所属服务集群不存在`则请求效果等同于不标记Tag 
		<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag.png" width=75%"/>  
<br></br>
+ 传递性    
`当调用链路某一步被标记Tag后，余下调用链路均会被标记该Tag` 
	+ 考虑如下场景Client -> ServiceA -> ServiceB  -> ServiceC -> ServiceD的嵌套调用     
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag_extends.png" width=85%"/>  
		+ 图1，`当所有服务不标记Tag，服务与服务呈网状路由`       	
		+ 图2，`为ServiceB，ServiceD部分服务标记Tag`  
		+ 图3，`当请求标记Tag时，服务与服务的路由被限制在绿色部分`     
<br></br>      
+ 场景举例
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%AE%89%E5%85%A8%E5%85%B3%E9%97%AD">安全关闭</a>]  
	`虽然框架支持安全关闭，但某些情况下(如应用代码Bug)资源释放失败会导致严重的后果：`
		+ 1，`数据库连接顺利释放`    
		+ 2，`后续其他资源释放失败(比如资源泄漏)`   
		+ 3，`由于步骤2导致安全关闭无法顺利完成`   
		+ 4，`后续更多请求进入服务但无法读取数据库导致服务异常`      
		+ 方案:
			+ `增加/切换Tag，使原本命中至该服务的请求改而请求其他服务`   
			+ `观察`@See[<a href="https://github.com/Kepler-Framework/Kepler-Admin">Kepler Admin</a>]`直到一定时间内没有任何请求进入该服务`
			+ `Kill -9`
			<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag_shutdown.png" width="100%"/> 
	+ 灰度发布  
		+ `考虑以下场景`  
			+ 1，Client调用@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-gray/server1/modules/interface/src/main/java/com/kepler/TestApp1.java">TestApp1</a>]接口
			+ 2，TestApp1接口的实现依赖于@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-gray/server2/modules/interface/src/main/java/com/kepler/TestApp2.java">TestApp2</a>]接口
			+ 3，TestApp2接口的实现依赖于@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-gray/server3/modules/interface/src/main/java/com/kepler/TestApp3.java">TestApp3</a>]接口    
			`假设TestApp3部署3台服务，如何进行灰度升级？`
			<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tag_gray.png" width="100%"/> 
		+ 方案:  
			+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-gray">示例下载</a>], 可用于对照以下流程。@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-gray/README.md">测试步骤</a>] 
			+ 1，更新Host1中TestApp3服务，并标记为Tag=gray    
			`此时Host1->TestApp3将不会有请求进入` 
			+ 2，开启Client灰度流量，并将灰度请求标记为Tag=gray。@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E8%B7%AF%E7%94%B1%E7%AD%96%E7%95%A5-Tag">TagFilter</a>]   
			`此时Host1—>TestApp3将有部分灰度请求进入(取决于Client的灰度力度)`
			+ 3，观察Client灰度流量    
			+ 4，灰度Host2->TestApp3和Host3->TestApp3，重复步骤(2，3)  
			`更新Host2->TestApp3后如无异常则将Client灰度力度切换为100%`   
			`此时Host3将不会有请求进入` 
			+ 5，服务更新完毕     
			`此时TestApp3所有Host均标记为Tag=gray，Client所有流量均标记为Tag=gray`  
			+ 6，关闭TestApp3所有服务标记(切换为默认)   
 			`首先查找标记Tag的服务集群，不存在则查找不标记Tag的服务集群(也就是默认服务集群)`
			+ 7，关闭Client灰度流量    
     