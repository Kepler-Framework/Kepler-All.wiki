+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Tag">基础概念 Tag</a>]
+ 如何开启
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-static">示例下载</a>], 可用于对照以下流程
  	+ Tag依赖于Header传递，由于Header默认关闭，通过：
  	@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-static/modules/client/src/test/resources/kepler.conf">com.kepler.header.Headers.enabled=true</a>]开启  
<br></br>
+ 如何指定静态Tag  
	+ 指定全局Tag
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-static">示例下载</a>], 可用于对照以下流程
		+ 通过指定配置@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-static/modules/client/src/test/resources/kepler.conf">com.kepler.host.host.tag=kepler</a>]开启全局Tag为kepler  
	+ 指定Profile Tag
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-Profile">Profile</a>]
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-static-profile">示例下载</a>], 可用于对照以下流程		
		+ 通过指定Profile可以为相同@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Service-Instance-&-Host">Host</a>]内的不同服务指定不同Tag
		@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-static-profile/modules/service/src/main/resources/kepler.conf">com.kepler.Testapp2.com.kepler.host.host.tag=kepler</a>]  
<br></br>
+ 如何指定动态Tag
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-dynamic">示例下载</a>], 可用于对照以下流程
	+ 通过@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/tag-dynamic/modules/client/src/test/java/com/kepler/MainTest.java"> HeadersContext.get().put(Host.TAG_KEY, 标签)</a>]   
	`可以在运行期间修改下次请求的Tag`  
<br></br>
+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/connection/http/TagFilter.java">TagFilter</a>]与HTTP服务    
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/tag-filter">示例下载</a>], 可用于对照以下流程    
	+ 如果Client为Web服务器，而Tag需要根据Http Requset进行动态的调整`  
	@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-Tag">灰度发布</a>]  
	+ 可以通过@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/connection/http/TagFilter.java">TagFilter</a>](extends HttpFilter)动态调整    
	`curl "http://127.0.0.1:6789/?_kepler.tag=kepler&access=HELLO"`，_keper.tag表示需要调整的Tag  