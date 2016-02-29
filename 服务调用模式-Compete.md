+ 作用        
变更`一请求一路由`策略为`一请求多路由`策略。   
客户端生成请求将会转发至`指定数量`的服务，`最快响应`的Response将作为结果。     
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/compete.png" width="100%"/>   
<br></br>
+ 如何使用  
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/compete">示例下载</a>], 可用于对照以下流程   
	+ 声明接口为@Compete，Span属性表示需要分发的请求数量  
	```   
	@Service(version = "0.0.1-compete")
	public interface TestApp {
		@Compete(span = 2)
		public String test(String kepler) throws Exception;
	}
	```
	+ `客户端`配置参数，激活Broadcast组件：
	```
	com.kepler.invoker.impl.CompeteInvoker.actived=true
	```
+ 使用限制
	+ Span越大，参与竞争的服务数量越多，线程消耗越大
<br></br>
+ 使用场景     
	+ 对耗时相对敏感的服务   
<br></br>
	