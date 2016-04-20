+ 作用    
`允许客户端订阅接口签名与本地存根(Interface)一致, 但版本号(Version)不同的服务`      
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/version-client">示例下载</a>], 可用于对照以下流程  
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/version-client/modules/interface/src/main/java/com/kepler/TestApp.java">本地存根</a>](Interface)为`0.0.1-version`
	```
		@Service(version = "0.0.1-version")
		public interface TestApp {
		...
		}
	```
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/version-client/modules/service/src/main/java/com/kepler/impl/TestApp2Impl.java">服务端</a>]版本为`0.0.2-version`	
	```
		@Autowired(version = { "0.0.2-version" })
		public class TestApp2Impl implements TestApp {
		...
		}
	```
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/version-client/modules/client/src/test/resources/kepler-runtime.xml">客户端</a>]指定服务版本
	```
		<bean id="test2" class="com.kepler.service.imported.ImportedServiceFactory" parent="kepler.service.imported.abstract">
			<constructor-arg index="0" value="com.kepler.TestApp" />
			<!-- Profile -->
			<constructor-arg index="1" value="" />
			<constructor-arg index="2" value="0.0.2-version" />
			<!-- Catalog -->
			<constructor-arg index="3" value="" />
		</bean>
	```