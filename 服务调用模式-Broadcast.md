+ 关于作用        
变更`一请求一路由`策略为`一请求全路由`策略。客户端生成请求将会转发至所有服务    
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/broadcast.png" width="100%"/>   
+ 如何使用  
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/broadcast">示例下载</a>], 可用于对照以下流程   
	+ 声明接口为@Broadcast
	```   
	@Service(version = "0.0.1-broadcast")
	public interface TestApp {
		@Broadcast
		public void test(String kepler) throws Exception;
	}
	```
	+ 客户端配置参数，激活Broadcast组件：
	```
	com.kepler.invoker.impl.BroadcastInvoker.actived=true
	```
+ 使用限制
	+ 仅作用于无需返回结果的服务(如public void ...)   
+ 异常处理  
	+ 仅所有服务均正常返回才表示成功，任一服务出现异常则表示调动失败(被调用服务需考虑幂等实现)   
+ 场景举例
	+ 本地缓存更新通知  
	