参数配置

+ 请求超时
	+ com.kepler.ack.impl.AckFuture.timeout   
	`int型，默认60000。以毫秒为单位的请求超时时间`  
	`作用于Client，支持Profile`  
	+ com.kepler.ack.impl.AckTimeOutImpl.demotion   
	`int型，默认Integer.Max。`  
	`作用于Client，支持Profile，支持动态参数。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]   
	如果@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E6%9C%8D%E5%8A%A1%E7%9B%91%E6%8E%A7">单位时间</a>]内超时次数高于该值则断开连接后尝试重连   
+ 偏好设置
	+ com.kepler.config.Profile.enabled   
	`boolean型，默认false。是否开启Profile`    
	`作用于Server/Client`    
+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]      
	+ com.kepler.config.impl.DefaultConfig.all  
	`boolean型，默认true。是否开启全容器动态参数`    
	`作用于Server/Client`  
	+ com.kepler.config.parser.ConfigParser4Data.format  
	`String型，默认yyyy-MM-dd hh:mm:ss。动态参数解析Date时使用的字符串格式`  
	`作用于Server/Client`  
+ 报文传输 
	+ com.kepler.connection.handler.CodecHeader.codec         
  	`enum，默认4(可选2，4，8)。黏包字节自身长度，需要Server/Client统一`    
	`作用于Server/Client`   
	+ com.kepler.connection.handler.DecoderHandler.adjust    
  	`double，默认0.75。Output预分配内存调整因子。` @See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/connection/handler/DecoderHandler.java">DecoderHandler</a>]     
	`作用于Server/Client`    
	+ com.kepler.connection.handler.EncoderHandler.adjust     
  	`double，默认0.75。Input预分配内存调整因子。` @See[<a href="https://github.com/Kepler-Framework/Kepler-All/blob/c149b0a671bcaf6116dab81727380ebc559987de/src/main/java/com/kepler/connection/handler/EncoderHandler.java">EncoderHandler</a>]          
	`作用于Server/Client`      
+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-Tag">Http Filter</a>]    
	+ com.kepler.connection.http.TagFilter.key          
  	`String，默认_kepler.tag。TagFilter对Http Request解析时使用的Parameter名称`  
+ 连接管理 For Client
	+ com.kepler.connection.impl.DefaultConnect.timeout   
	`int，默认5000。Connect Timeout`    
	`作用于Client`      
	+ com.kepler.connection.impl.DefaultConnect.buffer_send      
	`int，默认Integer.Max。Send Buffer`    
	`作用于Client`  
	+ com.kepler.connection.impl.DefaultConnect.buffer_recv     
	`int，默认Integer.Max。Recv Buffer`    
	`作用于Client`   
	+ com.kepler.connection.impl.DefaultConnect.establish_loop  
	`boolean，默认true。如果Server/Client部署在相同服务器，是否使用回路(Localhost)建立连接`    
	`作用于Client`  
	+ com.kepler.connection.impl.DefaultConnect.eventloop_shared     
	`boolean，默认true。是否共享IO线程池，非共享IO线程将为每个连接创建独立IO线程池`    
	`作用于Client`  
	+ com.kepler.connection.impl.DefaultConnect.eventloop_thread    
	`int，默认CPU数量 * 2。IO线程池大小`    
	`作用于Client`   
	+ com.kepler.connection.impl.DefaultConnect.fragement       
	`int，默认Integer.Max。最大报文长度`    
	`作用于Client`  
	+ com.kepler.connection.impl.DefaultConnect.establish_thread    
	`int，默认1。断线重连线程数量`    
	`作用于Client`  
	+ com.kepler.connection.impl.DefaultConnects.delay    
	`int，默认5000。以毫秒为单位的断线重连间隔`    
	`作用于Client`   
+ 连接管理 For Server
	+ com.kepler.connection.handler.ResourceHandler.resources       
  	`int，默认Integer.Max。Server允许的最大连接数量`      
	`作用于Server，支持动态参数`  
	+ com.kepler.connection.impl.DefaultServer.eventloop_parent         
  	`int，默认1。Accept IO线程池大小`      
	`作用于Server`  
	+ com.kepler.connection.impl.DefaultServer.eventloop_child         
  	`int，默认CPU数量 * 2。Event IO线程池大小`    
	`作用于Server`  
 	+ com.kepler.connection.impl.DefaultServer.buffer_send           
  	`int，默认Integer.Max。Send Buffer`      
	`作用于Server`  
 	+ com.kepler.connection.impl.DefaultServer.buffer_recv           
  	`int，默认Integer.Max。Recv Buffer`    
	`作用于Server`  
 	+ com.kepler.connection.impl.DefaultServer.idle_close           
  	`boolean，默认true。是否关闭IDEL超时连接`      
	`作用于Server`  
 	+ com.kepler.connection.impl.DefaultServer.idle_all           
  	`short，默认Short.Max。IDEL timeout for all`      
	`作用于Server`  
 	+ com.kepler.connection.impl.DefaultServer.idle_read          
  	`short，默认Short.Max。IDEL timeout for read`      
	`作用于Server`
 	+ com.kepler.connection.impl.DefaultServer.idle_write          
  	`short，默认Short.Max。IDEL timeout for write`      
	`作用于Server`
 	+ com.kepler.connection.impl.DefaultServer.fragement        
  	`int，默认Integer.Max。最大报文长度`     
	`作用于Server`
 	+ com.kepler.connection.impl.DefaultServer.binding        
  	`String，默认0.0.0.0。本地绑定IP`   
	`作用于Server`  
+ Header
	+ com.kepler.header.Headers.enabled  
	`boolean型，默认false。是否开启Header`   
	`作用于Server/Client`  
	+ com.kepler.header.impl.LazyHeaders.capacity  
	`int型，默认1。Header初始化大小`  
	`作用于Server/Client`    
+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Service-Instance-&-Host">Host</a>]  
	+ com.kepler.host.Host.priority   
	`int型，默认5。Host搭载服务(集合)的优先级`    
	`作用于Server，支持Profile`    
  	+ com.kepler.host.Host.tag   
	`String型，默认""。Host搭载服务(集合)的标签`     
	`作用于Server/Client，支持Profile`    
  	+ com.kepler.host.Host.token   
	`String型，默认UUID.random。Host搭载服务(集合)的`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%AE%89%E5%85%A8%E4%BB%A4%E7%89%8C">令牌</a>]       
	`作用于Server/Client，支持Profile`    
  	+ com.kepler.host.Host.group    
	`String型，默认System.env('USER')。Host搭载服务(集合)的业务组`     
	`作用于Server/Client，支持Profile`  
  	+ com.kepler.host.ServerHost.sid        
	`String型，默认UUID.random。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-ServerID(SID)">ServerID</a>]       
  	+ com.kepler.host.ServerHost.port     
	`int型，默认9876。本地端口嗅探起始端口。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E7%AB%AF%E5%8F%A3%E4%B8%8EPID">端口与PID</a>]       
	`作用于Server`  
  	+ com.kepler.host.ServerHost.range      
	`int型，默认1000。本地端口嗅探端口范围。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E7%AB%AF%E5%8F%A3%E4%B8%8EPID">端口与PID</a>]   
	`作用于Server`      
  	+ com.kepler.host.ServerHost.interval      
	`int型，默认500。以毫秒为单位的本地端口嗅探间隔。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E7%AB%AF%E5%8F%A3%E4%B8%8EPID">端口与PID</a>]   
	`作用于Server`      
  	+ com.kepler.host.ServerHost.stable      
	`boolean型，默认false。是否使用固定端口`   
	`作用于Server`  
  	+ com.kepler.host.ServerHost.pattern        
	`String型，默认.*。扫描本地IP时使用的网卡过滤模式`  
	`作用于Server`  
+ 路由策略
	+ com.kepler.host.impl.DefaultHostContext.routing  
	`String型，默认default(可选default，roundrobin)。路由策略，默认为随机`    
	`作用于Client，支持Profile，支持动态参数。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]  
+ 线程调整  
	+ com.kepler.thread.TreadFactory.max   
	`int型，默认CPU数量 * 2。Max线程数量`    
	`作用于Server/Client，支持动态参数。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]  
	+ com.kepler.thread.TreadFactory.core   
	`int型，默认CPU数量 + 1。Core线程数量`    
	`作用于Server/Client，支持动态参数。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]  
 	+ com.kepler.thread.TreadFactory.keepalive   
	`int型，默认60000。以毫秒为单位的KeepAlive时间`    
	`作用于Server/Client，支持动态参数。`@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E7%89%B9%E6%80%A7-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]  
  	+ com.kepler.thread.TreadFactory.queue   
	`int型，默认50。线程等待队列大小`    
	`作用于Server/Client`  