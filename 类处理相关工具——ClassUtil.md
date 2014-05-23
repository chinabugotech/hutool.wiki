#### 类处理工具 `ClassUtil`
这个工具主要是封装了一些反射的方法，使调用更加方便。而这个类中最有用的方法是`scanPackage`方法，这个方法会扫描classpath下所有类，这个在Spring中是特性之一，主要为[Hulu](https://github.com/looly/hulu)框架中类扫描的一个基础。下面介绍下这个类中的方法。

##### 1.`scanPackage`方法
此方法唯一的参数是包的名称，返回结果为此包以及子包下所有的类。方法使用很简单，但是过程复杂一些，包扫面首先会调用 `getClassPaths`方法获得ClassPath，然后扫描ClassPath，如果是目录，扫描目录下的类文件，或者jar文件。如果是jar包，则直接从jar包中获取类名。这个方法的作用显而易见，就是要找出所有的类，在Spring中用于依赖注入，我在[Hulu](https://github.com/looly/hulu)中则用于找到Action类。当然，你也可以传一个`ClassFilter`对象，用于过滤不需要的类。

##### 2.`getMethods`方法
此方法同Class对象的·getMethods·方法，只不过只返回方法的名称（字符串），封装非常简单。

##### 3.`getClassPaths`方法
此方法是获得当前线程的ClassPath，核心是`Thread.currentThread().getContextClassLoader().getResources`的调用。

##### 4.`getJavaClassPaths`方法
此方法用于获得java的系统变量定义的ClassPath。

##### 5.`parse`方法。
此方法封装了强制类型转换，首先会调用对象本身的`cast`方法，失败则尝试是否为基本类型（int,long,double,float等），再失败则尝试日期、数字和字节流，总之这是一个包容性较好的类型转换方法，省去我们在不知道类型的情况下多次尝试的繁琐。

##### 6.`parseBasic`方法
此方法被`parse`方法调用，专门用于将字符集串转换为基本类型的对象(Integer,Double等等)。可以说这是一个一站式的转换方法，JDK的方法名太别扭了，例如你要转换成Long，你得调用`Long.parseLong`方法，直接`Long.parse`不就行了……真搞不懂，所以才有了这个方法。

##### 7.`castToPrimitive`方法
这个方法比较别扭，就是把例如Integer类变成int.class，貌似没啥用处，忘了哪里用了，如果你能用到，就太好了。

##### 8.`getClassLoader`和`getContextClassLoader`方法
后者只是获得当前线程的ClassLoader，前者在获取失败的时候获取`ClassUtil`这个类的ClassLoader。

##### 9. ·newInstance·方法
实例化对象，封装了`Class.forName(clazz).newInstance()`方法。

##### 10.`cloneObj`方法
克隆对象。对于有些对象没有实现`Cloneable`接口的对象想克隆下真是费劲，例如封装Redis客户端的时候，配置对象想克隆下基本不可能，于是写了这个方法，原理是使用`ObjectOutputStream`复制对象流。