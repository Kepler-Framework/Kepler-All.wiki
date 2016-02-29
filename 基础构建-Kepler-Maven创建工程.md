+ 如何安装
	+ Clone Git项目至本地   
	`git clone https://github.com/Kepler-Framework/Kepler-Maven`
	+ 进入Kepler-Maven目录  
	`cd Kepler-Maven`
	+ 安装至Maven本地仓库  
	`mvn clean install`
	+ (可选)安装至Maven内网私服  
	`mvn clean deploy`
<br></br>
<br></br>
+ 构建项目  
mvn archetype:generate -DarchetypeGroupId=com.kepler \  
-DarchetypeArtifactId=kepler-maven \  
-DarchetypeVersion=0.0.6-SNAPSHOT
	+ -DarchetypeGroupId=com.kepler -DarchetypeArtifactId=kepler-maven  
	`Kepler_Maven坐标`
	+ -DarchetypeVersion=`0.0.6-SNAPSHOT`  
	`实际Kepler_Maven版本将所有不同，请注意替换` 
<br></br>
<br></br>
+ 构建参数  
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/maven_create.png" width="100%"/>
<br></br>
<br></br>
+ 目录结构  
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/maven_project.png" width="85%"/>
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/maven/modules">modules</a>]：`Maven聚合构建`
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/maven/modules/parent">parent</a>]：`项目共同配置，如需要引入的依赖包`
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/maven/modules/interface">interface</a>]：`服务接口`
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/maven/modules/service">service</a>]：`服务实现`
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/maven/modules/client">client</a>]：`服务客户端，可用于测试`
<br></br>
<br></br>
+ 导入项目(Eclipse Import)  
`点击Eclipse.File -> Import`，选择`Maven -> Existing Maven Projects`    
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/maven_modules.png" width="100%"/>  
<br></br>
<br></br>
+ 初始项目  
`由于构建时已划分模块，需将各模块安装至Maven仓库以供后续开发中能互相引用`  
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/maven_install.png" width="100%"/>   
	+ mvn clean install -DskipTests    
	`开始聚合构建`
		+ 为什么需要-DskipTests  
		Kepler Maven创建工程时会为@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/maven/modules/client/src/test/java/com/kepler/MainTest.java">Client</a>]创建JUnit并尝试连接服务进行测试，初始时需要跳过