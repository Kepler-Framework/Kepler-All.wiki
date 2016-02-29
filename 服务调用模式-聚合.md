+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Tag">Tag</a>]
+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/forkjoin">示例下载</a>, 可用于对照以下流程    
+ 考虑需求：  
`按Tag对服务分组，并对每个Tag对应分组发送请求后进行合并`     
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/forkjoin.png" width="90%"/>    
+ 如何使用   
	+ 为服务接口定@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/forkjoin/modules/interface/src/main/java/com/kepler/TestApp.java">@ForkJoin</a>]  
		+ fork为需要使用的@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/invoker/forkjoin/Forker.java">Fork策略</a>]   
		+ join为需要使用的@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/invoker/forkjoin/Joiner.java">Join策略</a>]  
+ 前提条件   
	+ 开启Header    
	@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/forkjoin/modules/client/src/test/resources/kepler.conf">com.kepler.header.Headers.enabled=true</a>]   
	+ 激活ForkJoin   
	@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/forkjoin/modules/client/src/test/resources/kepler.conf">com.kepler.invoker.forkjoin.impl.ForkJoinInvoker.actived=true</a>]    
	+ 配置需要Fork的Tag列表(以;分隔)，支持@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]     
	@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/forkjoin/modules/client/src/test/resources/kepler.conf">com.kepler.invoker.forkjoin.impl.ForkJoinInvoker.tags=tag_a;tag_b;tag_c</a>]   
	`可(强)选(制)的需要为所使用的Tags指定Profile，否则将使用全局统一Tags`    
	@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/forkjoin/modules/client/src/test/resources/kepler.conf">com.kepler.TestApp.com.kepler.invoker.forkjoin.impl.ForkJoinInvoker.tags=tag_a</a>] 
+ 自定义Foker/Joiner  
	+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/forkjoin-customer">示例下载</a>, 可用于对照以下流程   
	+ 通过Fork，Join属性指定策略(或默认@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/invoker/forkjoin/impl/Forker4Equals.java">Foker</a>]和@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/invoker/forkjoin/impl/Joiner4Complex.java">Joiner</a>]      
	```   
	@ForkJoin(fork = "my.forker", join = "my.joiner")   
	```     
	+ 当实现@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/7afbed085a0b5d8adbafb20cc3ed2613f8bf1a0b/forkjoin-customer/modules/client/src/main/java/com/kepler/demo/MyForker.java">Forker</a>]或@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/7afbed085a0b5d8adbafb20cc3ed2613f8bf1a0b/forkjoin-customer/modules/client/src/main/java/com/kepler/demo/MyJoiner.java">Joiner</a>]的Bean注册进@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/7afbed085a0b5d8adbafb20cc3ed2613f8bf1a0b/forkjoin-customer/modules/client/src/test/resources/kepler-runtime.xml">容器</a>]既可使用   
+ 适用场景  
	+ 聚合菜单
<img src="https://github.com/Kepler-Framework/Kepler-Images/blob/master/forkjoin%20_menu.png" width="90%"/>   
	`Joiner使用聚合策略，聚合更多菜单`    
	+ 选择价格   
<img src="https://github.com/Kepler-Framework/Kepler-Images/blob/master/forkjoin%20_price.png" width="90%"/>   
	`Joiner使用排序策略，选择更低价格`   
+ 注意事项   
采用@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Tag">Tag</a>]实现，如果指定Tag服务集群不存在则转而请求不标记Tag的服务集群   