+ 作用    
`如果服务被下游系统严重依赖，不能因为某项更新而造成下游系统的强制更新`    
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/multi-version.png" width="85%"/>    
+ 兼容发布    
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/version">示例下载</a>], 可用于对照以下流程  
	```
		@Autowired(version = { "0.0.1-version", "0.0.2-version" })
		public class TestAppImpl implements TestApp 
	```
	+ `Autowired允许指定version进行多版本发布，不指定则使用@Service.version属性`  