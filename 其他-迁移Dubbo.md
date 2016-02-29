###@See[<a href="http://dubbo.io/User+Guide-zh.htm#UserGuide-zh-%E5%BF%AB%E9%80%9F%E5%90%AF%E5%8A%A8">`关于Dubbo`</a>https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%9E%84%E5%BB%BA-Kepler-Maven%E5%88%9B%E5%BB%BA%E5%B7%A5%E7%A8%8B
+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate">示例下载</a>], 可用于对照以下流程  
+ 目录结构:   
	+ src/main/java
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/com/alibaba/dubbo/demo">com.alibaba.dubbo.demo.provider</a>]：
		`需要迁移的服务`
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/main/dubbo">main.dubbo</a>]：
		`Dubbo启动入口`
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/main/kepler">main.kepler</a>]：
		`Kepler启动入口`
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/dubbo-provider.xml">dubbo-provider.xml</a>]：
		`Dubbo服务端配置`
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/dubbo-consumer.xml">dubbo-consumer.xml</a>]：
		`Dubbo客户端配置`
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/kepler-service.xml">kepler-service.xml</a>]：
		`Kepler服务端配置`
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/kepler-client.xml">kepler-client.xml</a>]：
		`Kepler客户端配置`
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/kepler.conf">kepler.conf</a>]：
		`框架配置文件`
		+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/src/main/java/log4j.properties">log4j.properties</a>]：
		`可选`
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/migrate/pom.xml">pom.xml</a>]  
+ 推荐开启`-XX:+PrintGCDetails`

