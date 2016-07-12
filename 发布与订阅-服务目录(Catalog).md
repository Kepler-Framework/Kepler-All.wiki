+ 考虑如下场景  
`HttpFilter存在3种不同用途的实现服务，3种服务均有各自的服务集群。如何组成责任链？`
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/catalog.png" width="85%"/>  
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/catalog">示例下载</a>], 可用于对照以下流程 
 	+ 通过为`不同用途`服务发布`不同Catalog`以隔离依赖          
 	 	+ `发布service1`
 	 	```
 	 	@Autowired(catalog = "token")
 	 	public class TestAppImpl implements TestApp
 	 	```
 	 	+ `发布service2`
 	 	```
 	 	@Autowired(catalog = "valid")
 	 	public class TestAppImpl implements TestApp
 	 	```
 	 	+ `发布service3`
 	 	```
 	 	@Autowired(catalog = "log")
 	 	public class TestAppImpl implements TestApp
 	 	```
 	+ 引入不同用途的服务(@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/catalog/modules/client/src/test/resources/kepler-runtime.xml">ImportedServiceFactory</a>])
<br></br>
<br></br>
+ 与@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Tag">Tag</a>]的区别
	+ Catalog：  
	`静态筛选`。从注册中心筛选符合条件的服务并建立连接
	+ Tag：  
	`动态筛选`。从已建立连接@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Service-Instance-&-Host">Host</a>]筛选符合条件服务并发送请求