# CAP
CAP定理起源于计算机科学家埃里克·布鲁尔在2000年的分布式计算原则研讨会（Symposium on Principles of Distributed Computing（PODC））上提出的一个猜想。在2002年，麻省理工学院（MIT）的赛斯·吉尔伯特和南希·林奇发表了布鲁尔猜想的证明，使之成为一个定理。吉尔伯特和林奇证明的CAP定理比布鲁尔设想的某种程度上更加狭义。定理讨论了在两个互相矛盾的请求到达彼此连接不通的两个不同的分布式节点的时候的处理方案。
  
* Consistency 一致性    
* Availability 可用性  
* Partition tolerance 分区容错  
![资源隔离](https://github.com/william169/note/wiki/images/timg.jpeg)  
CA - 单点集群，满足一致性，可用性的系统，通常在可扩展性上不太强大。  
CP - 分布式系统，满足一致性，分区容忍必的系统，通常性能不是特别高。  
AP - 分布式系统，满足可用性，分区容忍性的系统，通常可能对一致性要求低一些。  
例子：  
Zookeeper保证CP  
Eureka保证AP  
Redis保证CP  

# BASE
思想是通过让系统放松对某一时刻数据一致性的要求来换取系统整体伸缩性和性能上改观，实现高性能，高可用。  
* 基本可用（Basically Available）
* 软状态（Soft state）
* 最终一致（Eventually consistent）