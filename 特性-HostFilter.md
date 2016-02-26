+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E8%B7%AF%E7%94%B1%E7%AD%96%E7%95%A5">路由策略</a>]  
+ 进入路由策略之前，可以选择性的对@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Service-Instance-&-Host">Host</a>]进行过滤    
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/filter-host">示例下载</a>], 可用于对照以下流程  
	+ 实现@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/filter-host/modules/client/src/main/java/com/kepler/PortHostFilter.java">HostFilter</a>]向@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/filter-host/modules/client/src/test/resources/kepler-runtime.xml">容器</a>]注册即可加载   
+ 通过以下参数配置开启定向发送请求过滤器：@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/router/filter/impl/AssumedFilter.java">AssumedFilter</a>]   
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/assume">示例下载</a>], 可用于对照以下流程  
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/assumed.png" width="100%"/>
	```
		com.kepler.router.filter.impl.AssumedFilter.enabled=true
	```   
	+ 如果@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/router/filter/impl/AssumedSelector.java">AssumedSelector</a>]指定Address不存在，则已经使用@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E8%B7%AF%E7%94%B1%E7%AD%96%E7%95%A5">路由策略</a>]进行请求   