+ 请求创建后，注册@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/protocol/RequestValidation.java">RequestValidation</a>]实现类可对其进行参数校验   
+ 校验分服务端校验或客户端校验，通过实现类@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/protocol/RequestValidation.java">Scope</a>]属性进行加载  
	+ 客户端校验   
		+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/validation">示例下载</a>, 可用于对照以下流程  
		+ 内置实现(Jsr303)引入kepler-protocol-jsr303-client.xml即可加载     
		```
		<import resource="classpath:kepler-protocol-jsr303-client.xml" />
		```  
	+ 服务端校验   
		+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/validation-service">示例下载</a>, 可用于对照以下流程  
		+ 内置实现(Jsr303)引入kepler-protocol-jsr303-service.xml即可加载     
		```
		<import resource="classpath:kepler-protocol-jsr303-service.xml" />
		```