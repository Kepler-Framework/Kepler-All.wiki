+ 关于作用        
变更`一请求一路由`策略为`一请求多路由`策略。   
客户端生成请求将会转发至所有服务并等待`最快返回`的响应作为结果。     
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
	+ 仅作用于无需返回结果的服务(如public void ...)   
	+ 如果需要返回结果，请参考@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E6%9C%8D%E5%8A%A1%E8%B0%83%E7%94%A8%E6%A8%A1%E5%BC%8F-ForkJoin">ForkJoin</a>]
<br></br>
<br></br>
+ 异常处理  
	+ 仅所有服务均正常返回才表示成功，任一服务出现异常则表示调动失败    
	`(被调用服务需考虑幂等实现)`      
<br></br>
+ 场景举例
	+ 本地缓存更新通知  
	