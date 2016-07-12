+ Header是什么    
`包裹在请求中,用以描述某些附加信息的元数据集合`
<br></br>
+ Header有效期  
`调用链中的所有节点(Serice/Client)均会保留链路之前的Header,并可以添加(覆盖)额外Header传递下去`  
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/header.png" width="90%"/>
<br></br>
+ 已使用场景  
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E8%B7%AF%E7%94%B1%E7%AD%96%E7%95%A5-Tag">Tag</a>]
 	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Trace">Trace</a>]
 	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%AE%89%E5%85%A8%E4%BB%A4%E7%89%8C-%E6%9C%8D%E5%8A%A1%E7%BA%A7%E5%88%AB">Token</a>]  
<br></br>
+ 可扩展接口  
 	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/5498bac1c265d67424db601972c268bfc703cd99/src/main/java/com/kepler/header/HeadersProcessor.java">HeadersProcessor</a>]  
 	`在调用链上添加Header`
 	 	+ public int sort()   
 	 	`指定同一调用链上多个HeadersProcessor的执行顺序`    
 	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/5498bac1c265d67424db601972c268bfc703cd99/src/main/java/com/kepler/header/HeadersContext.java">HeadersContext</a>]  
 	`获取上下文相关Header.` @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E8%B7%AF%E7%94%B1%E7%AD%96%E7%95%A5-HostFilter">HostFilter</a>]   
<br></br> 
+ Header与多线程请求  
`由于Header通过ThreadLocal进行传递,如果使用多线程调用将会造成调用链中的Header丢失`
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/bff4783f69001b9647341873b5bc9082c92771c7/src/main/java/com/kepler/thread/ThreadFactoryDelegate.java">ThreadFactoryDelegate(ExecutorService)</a>]提交多线程任务以保证Header传递
	+ @See[<a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/threads">示例下载</a>], 可用于对照以下流程 
  
