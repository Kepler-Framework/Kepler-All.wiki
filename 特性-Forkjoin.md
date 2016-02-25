+ @See[<a href="https://github.com/Kepler-Framework/Kepler-All/wiki/%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5-Tag">Tag</a>]
+ <a href="https://github.com/Kepler-Framework/Kepler-Example/tree/master/forkjoin">示例下载</a>, 可用于对照以下流程    
+ 考虑如下需求：  
`按Tag对服务分组，并对每个Tag对应分组发送请求后进行合并`   
<img src="https://raw.githubusercontent.com/Kepler-Framework/Kepler-Images/master/forkjoin.png" width="90%"/> 
```
@Service(version = "0.0.1-forkjoin")
public interface TestApp {
	@ForkJoin(fork = "equals", join = "complex")
	public Collection<String> test(String kepler) throws Exception;
}
```
 