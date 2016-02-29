+ 作用        
变更`一请求一路由`策略为`一请求多路由`策略。   
客户端生成请求将会转发至`指定数量`的服务，`最快响应`的Response将作为结果。     
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/compete.png" width="100%"/>   
<br></br>
+ 如何使用  
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/compete">示例下载</a>], 可用于对照以下流程   
	+ 声明接口为@Compete，Span表示需要分发的请求数量  
	```   
	@Service(version = "0.0.1-compete")
	public interface TestApp {
		@Compete(span = 2)
		public String test(String kepler) throws Exception;
	}
	```
	+ `客户端`配置参数，激活Compete组件：
	```
	com.kepler.invoker.impl.CompeteInvoker.actived=true
	```
	+ 支持Profile，支持@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]：
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/compete-span">示例下载</a>], 可用于对照以下流程   
	```
	com.kepler.config.Profile.enabled=true
	com.kepler.TestApp.com.kepler.invoker.impl.CompeteInvoker.span=1
	```
+ 使用限制
	+ Span越大，参与竞争的请求数量越多，线程消耗越大
<br></br>
<br></br>
+ 场景举例     
	+ 对耗时相对敏感的服务   
<br></br>
	