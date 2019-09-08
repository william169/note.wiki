# 一、Hystrix

Hystrix是Netflix开源的一款容错系统，使使用的系统具体强大的容错能力和鲁棒性。  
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

* **HystrixCommandProperties**

/* --------------统计相关------------------*/

// 统计滚动的时间窗口,默认:5000毫秒（取自circuitBreakerSleepWindowInMilliseconds）   
private final HystrixProperty metricsRollingStatisticalWindowInMilliseconds;   
// 统计窗口的Buckets的数量,默认:10个,每秒一个Buckets统计   
private final HystrixProperty metricsRollingStatisticalWindowBuckets; // number of buckets in the statisticalWindow   
// 是否开启监控统计功能,默认:true   
private final HystrixProperty metricsRollingPercentileEnabled;   
/* --------------熔断器相关------------------*/

// 熔断器在整个统计时间内是否开启的阀值，默认20。也就是在metricsRollingStatisticalWindowInMilliseconds（默认10s）内至少请求20次，熔断器才发挥起作用   
private final HystrixProperty circuitBreakerRequestVolumeThreshold;   
// 熔断时间窗口，默认:5秒.熔断器中断请求5秒后会进入半打开状态,放下一个请求进来重试，如果该请求成功就关闭熔断器，否则继续等待一个熔断时间窗口
private final HystrixProperty circuitBreakerSleepWindowInMilliseconds;   
//是否启用熔断器,默认true. 启动   
private final HystrixProperty circuitBreakerEnabled;   
//默认:50%。当出错率超过50%后熔断器启动
private final HystrixProperty circuitBreakerErrorThresholdPercentage;  
//是否强制开启熔断器阻断所有请求,默认:false,不开启。置为true时，所有请求都将被拒绝，直接到fallback 
private final HystrixProperty circuitBreakerForceOpen;   
//是否允许熔断器忽略错误,默认false, 不开启   
private final HystrixProperty circuitBreakerForceClosed; 

/* --------------信号量相关------------------*/

//使用信号量隔离时，命令调用最大的并发数,默认:10   
private final HystrixProperty executionIsolationSemaphoreMaxConcurrentRequests;   
//使用信号量隔离时，命令fallback(降级)调用最大的并发数,默认:10   
private final HystrixProperty fallbackIsolationSemaphoreMaxConcurrentRequests; 

/* --------------其他------------------*/

//使用命令调用隔离方式,默认:采用线程隔离,ExecutionIsolationStrategy.THREAD   
private final HystrixProperty executionIsolationStrategy;   
//使用线程隔离时，调用超时时间，默认:1秒   
private final HystrixProperty executionIsolationThreadTimeoutInMilliseconds;   
//线程池的key,用于决定命令在哪个线程池执行   
private final HystrixProperty executionIsolationThreadPoolKeyOverride;   
//是否开启fallback降级策略 默认:true   
private final HystrixProperty fallbackEnabled;   
// 使用线程隔离时，是否对命令执行超时的线程调用中断（Thread.interrupt()）操作.默认:true   
private final HystrixProperty executionIsolationThreadInterruptOnTimeout; 
// 是否开启请求日志,默认:true   
private final HystrixProperty requestLogEnabled;   
//是否开启请求缓存,默认:true   
private final HystrixProperty requestCacheEnabled; // Whether request caching is enabled.

* **HystrixCollapserProperties**

//请求合并是允许的最大请求数,默认: Integer.MAX_VALUE   
private final HystrixProperty maxRequestsInBatch;   
//批处理过程中每个命令延迟的时间,默认:10毫秒   
private final HystrixProperty timerDelayInMilliseconds;   
//批处理过程中是否开启请求缓存,默认:开启   
private final HystrixProperty requestCacheEnabled;

* **HystrixThreadPoolProperties**

/* 配置线程池大小,默认值10个. 建议值:请求高峰时99.5%的平均响应时间 + 向上预留一些即可 */   
private final HystrixProperty corePoolSize; 

/* 配置线程值等待队列长度,默认值:-1 建议值:-1表示不等待直接拒绝,测试表明线程池使用直接决绝策略+ 合适大小的非回缩线程池效率最高.所以不建议修改此值。 当使用非回缩线程池时，queueSizeRejectionThreshold,keepAliveTimeMinutes 参数无效 */   
private final HystrixProperty maxQueueSize;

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
【注】默认关闭的
2. 禁用单个FegionClient的Hystrix的支持  
3. fallback和fallbackFactory定义的类
【注】fallbackFactory相当于fallback的增强版，也就是说fallbackFactory的范围更广，到收集异常的边界处了。因此我们是可以利用fallbackFactory属性来打印fallback异常的。
配置Hystrix参数  
FeignClient类的注解上添加fallback并指定所需要降级的类，这个类实现FeignClient的接口即可。  
## Hystrix DashBoard
Maven：引入spring-cloud-starter-hystrix-dashboard
开启Hystrix DashBoard：添加@EnableHystrixDashboard注解  
访问Hystrix DashBoard：访问服务地址+hystrix访问服务地址+hystrix即可访问，例如：http://localhost:8002/hystrix  

* Feign集成了SpringCloud Ribbon和SpringCloud Hystrix。
* 如果同时启用Ribbon和Hystrix，需要注意超时配置：
* 线程池大小设置
* 超时时间设置



# 项目实例配置探讨

附：
停止开发
业界替代产品

Alibaba Sentinel
Sentinel 是阿里巴巴开源的一款断路器实现，目前在Spring Cloud的孵化器项目Spring Cloud Alibaba中。
Sentinel本身在阿里内部已经被大规模采用，非常稳定。因此可以作为一个较好的替代品。

Resilience4J
Resilicence4J 这也是Hystrix官方推荐的替代产品。
Resilicence4j还原生支持Spring Boot 1.x/2.x，而且监控也不像Hystrix一样弄Dashboard/Hystrix等一堆轮子，而是支持和Micrometer（Pivotal开源的监控门面，Spring Boot 2.x中的Actuator就是基于Micrometer的）、prometheus（开源监控系统，来自谷歌的论文）、以及Dropwizard metrics（Spring Boot曾经的模仿对象，类似于Spring Boot）进行整合。
