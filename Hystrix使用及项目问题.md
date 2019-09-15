* 原生Hystrix
* SpringCloud Hystrix组件
* 项目实例问题讨论

# 一、原生Hystrix

Hystrix是Netflix开源的一款容错系统，使使用的系统具体强大的容错能力和健壮性（鲁棒性）。  
[https://github.com/Netflix/Hystrix](https://github.com/Netflix/Hystrix)

## 功能说明：
* 对调用接口服务失败提供保护和控制
* 快速失败及迅速返回
* 降级处理
* 依赖服务不可用导致雪崩效应
* 监控、报警灯
雪崩示意图
![雪崩](https://github.com/william169/note/wiki/images/xuebeng.png)
## 主要功能模块
1. 资源隔离（仓壁模式）：
* 服务线程与资源访问线程分隔开，调用线程不至因为服务调用长时间阻塞导致阻塞；
每个或每组服务线程使用一个线程池，多个线程池模式方式因某类服务问题影响其他服务。

![资源隔离](https://github.com/william169/note/wiki/images/xcgl.png)

* 信号量来限制单个服务提供者的并发量，通过信号量控制系统负载，起限流作用。
2. 断路器：
默认关闭-打开-半开   调用频率、时间窗口等策略模式。
3. 服务降级：
FallBack方式执行返回结果。
4. 结果cache：
请求结果缓存起来，下一个具有相同key的请求将直接从缓存中取出结果，减少请求开销。
5. 合并请求collapsing：
支持N个请求自动合并为一个请求，这个功能在有网络交互的场景下尤其有用，比如每个请求都要网络访问远程资源，如果把请求合并为一个，将使多次网络交互变成一次，极大节省开销。重要一点，两个请求能自动合并的前提是两者足够“近”，即两者启动执行的间隔时长要足够小，默认为10ms，即超过10ms将不自动合并。


## 处理主流程
![Dashboard](https://github.com/william169/note/wiki/images/hystrix-command-flow-chart.png)
* 命令封装与执行（命令模式-调用者与实现者解耦-不侵入服务费业务逻辑代码）
* 结果缓存是否可用
* 断路器是否打开
* 是否有资源（**线程池模式-可用线程数或信号量模式-队列是否已满**）
* 执行业务逻辑
* 正确返回结果或超时等异常结果
HystrixCommand、HystrixObservableCommand（具体使用略）

## 参数说明
[https://github.com/Netflix/Hystrix/wiki/Configuration](https://github.com/Netflix/Hystrix/wiki/Configuration)  

## Hystrix Dashboard服务监控
* 仪表盘图说明
![Dashboard](https://github.com/william169/note/wiki/images/bd.png)
* Turbine 集群监控（多个微服务）
![Turbine](https://github.com/william169/note/wiki/images/ybp.png)
# 二、SpringCloud Hystrix组件 
## 配置使用
1. Maven：引入spring-cloud-starter-netflix-hystrix  
![Maven](https://github.com/william169/note/wiki/images/WechatIMG279.png)  
2. 开启Hystrix  
添加@EnableCircuitBreaker注解来开启Hystrix，也可以直接添加@SpringCloudApplication注解，@SpringCloudApplication包含@SpringBootApplication，@EnableDiscoveryClient，@EnableCircuitBreaker。  
![开启Hystrix](https://github.com/william169/note/wiki/images/WechatIMG280.png)  
3. 使用
@DefaultProperties(defaultFallback = "defaultFallback")：设定默认降级方法
@HystrixCommand(fallbackMethod = "fallback"）：设定某个方法的降级方法
其中注解中的@HystrixProperty中的参数可以在HystrixCommandProperties类中去查找，关于其属性的含义可以参考官方文档。  
![使用](https://github.com/william169/note/wiki/images/WechatIMG281.jpeg)  
## Feign中使用Hytrix
【注】由于在Feign包中已经包含了Hystrix，所以我们不用重新引用Hystrix。
1. 开启Hystrix功能  
![Turbine](https://github.com/william169/note/wiki/images/WechatIMG282.jpeg)  
2. 禁用单个FegionClient的Hystrix的支持  
![Turbine](https://github.com/william169/note/wiki/images/WechatIMG287.jpeg)  
![Turbine](https://github.com/william169/note/wiki/images/WechatIMG288.jpeg)  
3. fallback和fallbackFactory定义的类
![Turbine](https://github.com/william169/note/wiki/images/WechatIMG284.jpeg)  
![Turbine](https://github.com/william169/note/wiki/images/WechatIMG289.jpeg)  
![Turbine](https://github.com/william169/note/wiki/images/WechatIMG290.jpeg)  
【注】fallbackFactory相当于fallback的增强版，也就是说fallbackFactory的范围更广，到收集异常的边界处了。因此我们是可以利用fallbackFactory属性来打印fallback异常的。
4. 配置Hystrix参数（application.yml）  
![Turbine](https://github.com/william169/note/wiki/images/WechatIMG283.jpeg)  

## Hystrix DashBoard
Maven：引入spring-cloud-starter-hystrix-dashboard  
开启Hystrix DashBoard：添加@EnableHystrixDashboard注解  
访问Hystrix DashBoard：访问服务地址+hystrix访问服务地址+hystrix即可访问，例如：http://localhost:8002/hystrix  

# 三、项目实例问题讨论
【问题引入： 配置超时时间超长（20000ms）问题】  
假如某个接口响应时间超过10s，那线程池的线程都在处理这个10个响应无法释放，导致无可用线程处理其他请求，导致所有外部请求都无法响应。  
所以不能为了认为让系统不超时就配制很大的超时时间，这样会是整个系统都无响应。  
具体方法： 假如首先保证了被调用服务接口服务200ms以内，那1s1个线程可以处理5个请求，那假如线程池大小为10，则1s内我们的服务支持并发数QPS为50。  
所以一定要综合根据不同的被调用方的处理能力合理全局和单独配置的服务调用方的Hystrix参数。  

## 合理配置方式： 
![Turbine](https://github.com/william169/note/wiki/images/WechatIMG303.png)  
1. 重点超时配置  
【注】Feign集成了SpringCloud Ribbon和SpringCloud Hystrix，需要让 Hystrix 的超时时间大于 Ribbon 的超时时间，否则 Hystrix 命令超时后，该命令直接熔断，重试机制就没有意义了。
2. 线程池模式的核心线程数配置 
【注】默认值10个. 建议值:请求高峰时99.5%的平均响应时间 + 向上预留一些即可。
3、优化其他参数配置  
4. 努力减少自身服务业务的响应时间（cache，NOsql等）
【注】尽量保证接口服务小于500ms，200左右比较好，大于1s的接口必须优化。
5. 通过DashBoard监控等工具监控自身服务健康状态  
【注】
* 通过数据监控有问题的接口服务调用，及时处理； 
* 配置项目免登接口地址。

## 业界替代产品
【Hystrix停止开发和维护】
1. Alibaba Sentinel
Sentinel 是阿里巴巴开源的一款断路器实现，目前在Spring Cloud的孵化器项目Spring Cloud Alibaba中。
Sentinel本身在阿里内部已经被大规模采用，非常稳定。因此可以作为一个较好的替代品。 
2. Resilience4J
Resilicence4J 这也是Hystrix官方推荐的替代产品。
Resilicence4j还原生支持Spring Boot 1.x/2.x，而且监控也不像Hystrix一样弄Dashboard/Hystrix等一堆轮子，而是支持和Micrometer（Pivotal开源的监控门面，Spring Boot 2.x中的Actuator就是基于Micrometer的）、prometheus（开源监控系统，来自谷歌的论文）、以及Dropwizard metrics（Spring Boot曾经的模仿对象，类似于Spring Boot）进行整合。
