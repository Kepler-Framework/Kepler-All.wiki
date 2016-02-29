+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-%E7%BA%BF%E7%A8%8B%E6%A8%A1%E5%9E%8B">线程模型</a>]  
+ 如果服务耗时在指定周期内保持在极低范围则该服务后续请求将使用IO线程执行   
`减少线程切换带来的额外开销`     
	+ 通过以下参数配置关闭提升策略，默认为开启：
	```
		com.kepler.promotion.impl.DefaultPromotion.enabled=false	
	```
	+ 通过以下参数配置指定周期范围，默认为8次：
	```
		com.kepler.promotion.impl.DefaultPromotion.times=8
	```
	支持Profile，支持动态参数。@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]        
	+ 通过以下参数配置指定耗时阀值，默认为1ms
	```
		com.kepler.promotion.impl.DefaultPromotion.elapse=1
	```
	支持Profile，支持动态参数。@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE-%E5%8A%A8%E6%80%81%E5%8F%82%E6%95%B0">动态参数</a>]         