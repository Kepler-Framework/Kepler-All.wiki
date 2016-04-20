+ 作用    
`允许客户端订阅接口签名与本地存根(Interface JAR)一致, 但版本号(Version)不同的服务`      
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/version-client">示例下载</a>], 可用于对照以下流程  
	```
		@Autowired(version = { "0.0.1-version", "0.0.2-version" })
		public class TestAppImpl implements TestApp 
	```
	+ `Autowired允许指定version进行多版本发布，不指定则使用@Service.version属性`  