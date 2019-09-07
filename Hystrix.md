一、Hystrix

[https://github.com/Netflix/Hystrix](https://github.com/Netflix/Hystrix)

![Dashboard](https://github.com/william169/note/wiki/images/hystrix-command-flow-chart.png)

参数说明
附github地址 blog地址

Hystrix Dashboard服务监控
仪表盘图说明
![Dashboard](https://github.com/william169/note/wiki/images/bd.png)


二、SpringCloud Hystrix组件 
使用方式


SpringCloud Feign使用方式

SpringCloud Feign集采了SpringCloud Ribbon
SpringCloud Feign集采了SpringCloud Hystrix

Ribbon和Hystrix 超时配置注意事项

Dashboar 监控单个应用
Turbine 集群监控

本地实例

附：
停止开发
业界替代产品

Alibaba Sentinel
Sentinel 是阿里巴巴开源的一款断路器实现，目前在Spring Cloud的孵化器项目Spring Cloud Alibaba中。
Sentinel本身在阿里内部已经被大规模采用，非常稳定。因此可以作为一个较好的替代品。

Resilience4J
Resilicence4J 这也是Hystrix官方推荐的替代产品。
Resilicence4j还原生支持Spring Boot 1.x/2.x，而且监控也不像Hystrix一样弄Dashboard/Hystrix等一堆轮子，而是支持和Micrometer（Pivotal开源的监控门面，Spring Boot 2.x中的Actuator就是基于Micrometer的）、prometheus（开源监控系统，来自谷歌的论文）、以及Dropwizard metrics（Spring Boot曾经的模仿对象，类似于Spring Boot）进行整合。