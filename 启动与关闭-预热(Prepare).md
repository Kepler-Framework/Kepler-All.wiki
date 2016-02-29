+ 作用  
`允许在启动服务容器前进行必要的初始化操作`
<br></br>
<br></br>
+ 如何使用   
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/prepare">示例下载</a>], 可用于对照以下流程  
	+ 通过参数配置允许指定一组以;分隔的@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/prepare/modules/service/src/main/java/com/kepler/impl/TestPrepare.java">Prepare</a>]实现类：
	```
		com.kepler.main.Prepare.class=com.kepler.impl.TestPrepare	
	```
`实现类必须提供无参默认构造以便初始化`  