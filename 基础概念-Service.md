+ 传统接口模型
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/tradition.png" width="90%"/>    
`以上是一个良好的，基于接口依赖的设计。`
	+ Service Interface：`定义了接口契约`
	+ Service Impl：`实现了接口`
	+ Invoker：`通过契约申明的条件(参数/返回值)完成调用`  
`从以上案例可以看出，接口可能存在多种实现。而使用者也会选择接口的特定实现进行调用。`
<br></br>
<br></br>
+ 传统接口模型在分布式环境下的困扰   
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/distribution.png" width="90%"/>   
	+ `服务调用者如何与服务建立联系？`
	+ `服务调用者该使用服务什么版本？`
	+ `如果是`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%8F%91%E5%B8%83%E4%B8%8E%E8%AE%A2%E9%98%85-%E6%9C%8D%E5%8A%A1%E7%9B%AE%E5%BD%95(Catalog)">极为抽象的接口</a>]`(如Filter)，服务调用者如何按需依赖？`
<br></br>
<br></br>
+ Kepler Service是什么   
`Service是服务在分布式环境中的抽象表示，完整的Service由以下组成：`
	+ Service Interface： 
	`等同于单机接口的契约`
	+ Version：
	`服务发布/订阅版本`
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%8F%91%E5%B8%83%E4%B8%8E%E8%AE%A2%E9%98%85-%E6%9C%8D%E5%8A%A1%E7%9B%AE%E5%BD%95(Catalog)">Catalog</a>]：
	`服务目录`
	+ 以@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-Catalog">通知服务</a>]案例描述Version和Catalog：
		+ `原始需求，使用普通邮件通知表示为catalog=mail&version=0.0.1`
		+ `迭代需求，使用标题邮件通知表示为catalog=mail&version=0.0.2`
		+ `新增需求，使用推送消息通知表示为catalog=push&version=0.0.1`
<br></br>
<br></br>
+ Kepler Service在发布与订阅中的作用
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/service.png" width="100%"/>
	+ 发布/订阅过程中，Service为接口在Version + Catalog维度上的唯一标识
		+ `服务发布者通过Service告知注册中心自身发布(Export)的服务维度`
		+ `服务调用者通过Service告知注册中心自身依赖(Import)的服务维度`