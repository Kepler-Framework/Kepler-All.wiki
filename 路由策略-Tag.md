+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Tag">基础概念 Tag</a>]
+ 如何使用  
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-static">示例下载</a>], 可用于对照以下流程
  	+ Tag依赖于Header传递，由于Header默认关闭，通过：   
  	@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-static/modules/client/src/test/resources/kepler.conf">com.kepler.header.Headers.enabled=true</a>]开启  
<br></br>
	+ 指定静态Tag  
		+ 指定Host Tag，`为Host搭载的所有Service Instance指定相同Tag`      
			+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-static">示例下载</a>], 可用于对照以下流程
			+ 通过指定配置@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-static/modules/client/src/test/resources/kepler.conf">com.kepler.host.host.tag=kepler</a>]指定Host Tag为kepler  
		+ 指定Profile Tag
			+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-static-profile">示例下载</a>], 可用于对照以下流程		
			+ 通过指定Profile可以为相同@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Service-Instance-&-Host">Host</a>]内的不同服务指定不同Tag
			@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-static-profile/modules/service/src/main/resources/kepler.conf">com.kepler.Testapp2.com.kepler.host.host.tag=kepler</a>]  
<br></br>
	+ 指定动态Tag
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-dynamic">示例下载</a>], 可用于对照以下流程
		+ 通过@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-dynamic/modules/client/src/test/java/com/kepler/MainTest.java"> HeadersContext.get().put(Host.TAG_KEY, 标签)</a>]   
		`可以在运行期间修改下次请求的Tag`  
<br></br>
+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/connection/http/TagFilter.java">TagFilter</a>]与HTTP服务    
	+ 作用  
	`将HTTP Request中指定参数值作为Tag。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Tag">灰度发布</a>]    
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-filter">示例下载</a>], 可用于对照以下流程   
	+ 开启TagFilter后通过     
	`curl http://127.0.0.1:6789/?_kepler.tag=kepler&access=HELLO`，调整Tag为kepler   
	+ 通过参数配置可以调整Request中指定参数    
	`com.kepler.connection.http.TagFilter.key=_kepler.tag`  
<br></br>
+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Header">多线程传递</a>]