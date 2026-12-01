# 策略路由（PBR）的作用？
PBR策略路由最显著的特点是直接作用于数据平面（路由策略在控制层面，例如过滤BGP路由或修改属性、普通IP转发按照目的地址在FIB中做最长前缀匹配）
PBR策略路由，相比于普通IP的最长前缀匹配，还可以根据源地址、协议、端口等条件匹配流量，为他指定下一跳。比如双ISP出口，可以让办公网走ISP A，访客网走ISP B，而原来的路由表不变。
![alt text](images/策略路由PBR/image-6.png)
# 什么时候PBR会优先？
什么时候 PBR 会优先？ 以 Cisco IOS 为例，`set ip next-hop` 让命中流量优先尝试策略下一跳。`set ip default next-hop` 则先看目的地址有没有比默认路由更具体的路由，只有没有具体路由时才尝试策略指定的默认下一跳。
# 没命中或下一跳故障怎么办
没命中通常走普通目的路由。命中了但下一跳失效，要看平台、配置和故障检测方式。双 ISP 场景里，即使本地接口是 up、邻居可达，运营商上游也可能已经断了。面试可以补一句，用 IP SLA + Track 之类的机制检测上游可达性，再按配置切换到备用下一跳或回退到普通路由。

# 策略路由 PBR,RIB,NAT,IPSEC 执行顺序？

![alt text](images/策略路由PBR/image.png)
![alt text](images/策略路由PBR/{383CDB64-CE21-433E-8D81-3432C7CEA349}.png)


# 策略路由转发规则？策略路由 deny 了，还能通过路由表转发吗？

![alt text](images/策略路由PBR/image-4.png)

# PBR 的类型？

![alt text](images/策略路由PBR/image-5.png)
