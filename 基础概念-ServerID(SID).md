+ SID是什么  
	+ SID指当前服务进程在整个分布式环境中的唯一ID  
	SID变动将影响@See[<a href="https://github.com/Kepler-Framework/Kepler-Admin">Kepler Admin</a>]统计结果
<br></br>
<br></br>
+ SID做什么  
`考虑以下场景`
	+ Server A在T1时间正常运行，并且向@See[<a href="https://github.com/Kepler-Framework/Kepler-Admin">Kepler Collect</a>]回收数据
	+ Server A在T2时间故障停机，停止向@See[<a href="https://github.com/Kepler-Framework/Kepler-Admin">Kepler Collect</a>]回收数据
	+ Server A在T3时间恢复运行，恢复向@See[<a href="https://github.com/Kepler-Framework/Kepler-Admin">Kepler Collect</a>]回收数据  
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/sid.png" width="80%"/>  
`利用SID分布式环境中唯一的(语义)特性，可以保证以上场景发生后Server A后续回收数据的延续性`
<br></br>
<br></br>
+ SID的生成
	+ 如果使用@See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%9E%84%E5%BB%BA-%E6%89%93%E5%8C%85%E4%B8%8E%E9%83%A8%E7%BD%B2">Kepler-Maven<a>]创建工程，则@See[<a href="https://github.com/Kepler-Framework/Kepler-Example/blob/master/maven/modules/service/src/bin/run.sh">run.sh</a>]将生成SID并保存在当前目录 
	+ 如果自行构建则需在启动时指定SID
		+ 如添加启动参数:  
		`java -jar -Dcom.kepler.host.impl.serverhost.sid=[指定SID值] [Kepler工程启动包]`
		+ 或添加kepler.conf:  
		`com.kepler.host.impl.serverhost.sid=[指定SID值]`
	+ 如果均不指定则默认使用UUID替代