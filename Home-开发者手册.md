* 参与
	* [源码构建](#源码构建)
* 基础概念
	* [Header](#Header)
* 框架设计
	* [服务发现](#服务发现)
	* [客户端调用](#客户端调用)
	* [连接管理](#连接管理)
	* [暴露服务](#暴露服务)
	* [服务端调用](#服务端调用)
	* [序列化策略](#序列化策略)
	* [动态配置](#动态配置)
	
## 参与
### [源码构建](id:源码构建)
####Git:

用下面命令checkout代码:

```
git clone https://github.com/Kepler-Framework/Kepler
```

## 基础概念
### [Header](id:Header)
* 考虑一个调用过程：A->B、B->C、C->D。我们需要将一些信息沿着调用线路传下去，比如标签、调用者（RequestId）等信息。我们把这些信息叫做头信息。

* Kepler中，用HeadersContext来负责每个请求的Header的传播。当A执行B的RPC调用时会把Header信息序列化到请求中，这样B在接受到用户的请求后就可以将A的Header信息反序列化出来，并在调用C时候继续把它传递下去。

	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/header_transition.png" width="100%"/>


## 框架设计
### [服务发现](id:服务发现)
	
* Zookeeper来实现服务的发现。

* 服务实例信息包含服务类型、服务优先级和Tag等信息。

* 新节点加入
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/serv_disc_add.png" width="100%"/>
	
	* 新节点加入后，将实例信息其放入容器内，并与其建立连接
* 节点变更
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/serv_disc_mod.png" width="100%"/>
	
	* 节点变更后（通常是节点的Tag、优先级等信息的变更），将原来的实例信息取出，并将更新后的实例信息放入容器内。
	
* 节点退出
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/serv_disc_rm.png" width="100%"/>
	
	* 节点退出后，将实例信息移出，但保留原有连接。
	* 保持原有连接的目的是防止Zookeeperk瞬断带来的重练的消耗。

### [连接管理](id:连接管理)

* 状态机
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/host_statemachine.png" width="100%"/>
	* 客户端仅会选取Active状态的实例执行

### [客户端调用](id:客户端调用)
* Ack概念
	
	客户端的调用在Netty线程里是不阻塞的，为了等待服务端的结果返回，需要将等待的逻辑从Netty的IO线程中分离开来。Ack是回执，客户端调用在业务线程，他把把回执放入容器中，同时将请求发给Netty；服务端有返回时，将结果填充到相应的Ack中。从而实现等待逻辑与Netty线程的分离。

* 同步调用
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/client_invoke.png" width="100%"/>

* 异步调用
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/client_invoke_async.png" width="100%"/>

* 实例选择
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/host_router.png" width="100%"/>
	
### [暴露服务](id:暴露服务)

* 服务端的服务实例需要暴露，使得客户端可以调用。服务的实例信息存储在Zookeeper上
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/exported.png" width="100%"/>
	* ProxyInvoker: 代理类
	* Context: 存放服务的容器	
	
### [服务端调用](id:服务端调用)

* Server端会启动Netty线程来接受客户端的请求。详细流程如下

	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/server_rpc.png" width="100%"/>



### [动态配置](id:动态配置)
* 动态Config
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/dynamic_config.png" width="100%"/>

	* Zookeeper上会存一份服务的配置信息。当Zookeeper上节点的内容发生变化时会通知相关的配置变更组件。变化的一组配置项记为$$${X_1,X_2, X_3}$$$。配置项$$${X_a}$$$的回调方法记为$$${Ma}$$$
	
	* 配置变化处理组件后会调用每个配置项的回调方法。对于每个变化的配置项$$${X_a}$$$，都会执行他的回调方法$$${M_a}$$$
	
	* 配置变更回调后，通知ConfigAware变更完成


### [序列化策略](id:序列化策略)

* Kepler支持服务端和客户端不同的序列化策略，请求中的Serial ID字段表示采用的序列化策略。
	<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/dev_guide/serial.png" width="100%"/>
* 序列化策略可以通过动态配置在线修改。
* 应用场景
	* Hessian序列化特点是压缩比高、序列化时间长；Jackson序列化的特点是压缩比低、序列化时间快。
	* 当服务的带宽不是瓶颈，但对服务的响应时间要求较高时，可以使用Jackson序列化；反之当服务端流量上升，对带宽形成压力时就可以动态切成Hessian序列化


* @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki">Home</a>]
* @See[<a href="">使用者手册</a>]
* @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/开发者手册">开发者手册</a>]
* @See[<a href="">管理员手册</a>]