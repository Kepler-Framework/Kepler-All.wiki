+ 请求创建后，注册@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/protocol/RequestValidation.java">RequestValidation</a>]实现类可对其进行参数校验   
+ 校验分服务端校验或客户端校验，通过@See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/protocol/RequestValidation.java">Scope</a>]属性进行加载  
	+ 客户端校验   
		+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/validation">示例下载</a>, 可用于对照以下流程  
		+ 内置实现(Jsr303)引入kepler-protocol-jsr303-client.xml即可加载     
		```
		<import resource="classpath:kepler-protocol-jsr303-client.xml" />
		```  
	+ 服务端校验   
		+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/validation-server">示例下载</a>, 可用于对照以下流程  
		+ 内置实现(Jsr303)引入kepler-protocol-jsr303-service.xml即可加载     
		```
		<import resource="classpath:kepler-protocol-jsr303-service.xml" />
		```
+ 自定义实现  
	+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/validation-customer">示例下载</a>, 可用于对照以下流程  
	+ 通过实现@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/validation-customer/modules/client/src/test/java/com/kepler/MyValidation.java">RequestValidation</a>]并注册进@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/validation-customer/modules/client/src/test/resources/kepler-runtime.xml">容器</a>]进行加载  