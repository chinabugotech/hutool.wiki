很多时候我们为了在类中加日志不得不写一行，而且还要去手动改XXX这个类名

```Java
private static Logger log = LoggerFactory.getLogger(XXX.class);
```

第二个问题，我特别喜欢这种形式： 

```java
log.info("我在XXX 改了 {} 变量", "name");
既省去了可恶的isInfoEnabled()的判断，还避免了拼接字符串，但是呀
log.error("错误消息", e);
```

这样就不支持了，烦躁……

写多了就觉得这种厌烦的工作实在让人无法忍受，于是就封装了下。

Demo：

```Java
import org.slf4j.Logger;

import xxx.Log;

public class Test {
	private static Logger log = LogFactory.get();
	
	public static void main(String[] args) {
		//第一种使用方法（效率低）
		StaticLog.debug("我是一条debug消息");
		
		//第二种使用方法
		StaticLog.debug(log, "我是一条debug消息 {} {}", "参数1", "参数2");
		
		RuntimeException e = new RuntimeException("错误");
		
		//第一种使用方法（效率低）
		StaticLog.error("我是一条error消息");
		
		//第二种使用方法
		StaticLog.error(log, e, "<-异常对象放前面, 我是一条带参数的error消息 {} {}", "参数1", "参数2");
	}
}
```

总结下来如果日志比较少，可以直接使用静态方法StaticLog.xxx，如果日志量很大，那么首先要构建好Logger，使用：

```Java
private static Logger log = LogFactotry.get();

log.debug("This is {} log", Level.DEBUG);
log.info("This is {} log", Level.INFO);
log.warn("This is {} log", Level.WARN);
log.error("This is {} log", Level.ERROR);
```

比之前简短了很多，而且随便复制。 
调用`log.xxx(log, "消息");`

对于不能使用format的情况，我把Throwable放在前面了，这样就可以使用动态参数了 `Object... argument`

好吧，就到这里，欢迎批评指正以及提供意见~~~ 