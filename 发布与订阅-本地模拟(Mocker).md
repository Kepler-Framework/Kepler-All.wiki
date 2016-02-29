+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E8%B7%AF%E7%94%B1%E7%AD%96%E7%95%A5">路由策略</a>]   
+ 服务无法找到合适的@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Service-Instance-&-Host">Host</a>]默认将抛出异常   
+ 如果开启@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/mock/Mocker.java">Mocker</a>]则服务会将无法路由的请求转发并获取本地模拟结果
+ 如何开启
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/mock">示例下载</a>], 可用于对照以下流程  
	+ 通过以下配置开启：
	```
		com.kepler.mock.impl.DefaultMockerContext.mock=true
	```   
	+ 或开启Profile，支持动态参数。@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]    
	```
		com.kepler.config.Profile.enabled=true   
		com.kepler.TestApp2.com.kepler.mock.impl.DefaultMockerContext.mock=true   
	```   
	+ 实现@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/mock/modules/client/src/main/java/com/kepler/demo/MockTest1App.java">Mocker</a>]并注册进@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/mock/modules/client/src/test/resources/kepler-runtime.xml">容器</a>]即可加载  
