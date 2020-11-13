## DeFiBus&EventMesh SIG 

### 第一次会议-20201112

时间：2020年11月 12日，下午17:00 - 18:00  
主持人：陈广胜  
会议链接：[DeFiBus&Event Mesh SIG Call  1](https://meeting.tencent.com/detail.html?mtoken=3K4ioHEm*C3dWMi1kfYQ8i2*XVyeF81EEpKwTs7NAntKLhusFneWQg__&meetingcode=320657600&sdkappid=1400115281&show8k=0) （腾讯会议）  
会议 ID：320657600  



#### 参会者登记

1. 陈广胜

2. 杨哲

3. 刘攀腾

4. 李佳

5. 李慧敏

6. 颜宏冰

7. 熊梦飞

8. 刘建刚

9. 梁炜强

10. 陈翼

11. 梁荣华

12. 贺繁

     

#### 会议议题 (20 ~ 25 min)

1. DeFiBus&EventMesh SIG kickoff （5 min）√  
        a. 本 SIG 提供志同道合的人共同学习和交流的平台，供大家交流了解 DeFiBus&EventMesh。
2. meeting 简单介绍 （5 min）√  
        a. 昵称设置为名字-公司名  
        b. 简单介绍自己，了解 DeFiBus&EventMesh 的时间及概况，或者公司是否有相关实践
3. 预计讨论的活动内容 （5 min）  
        a. DeFiBus&EventMesh的发展规划（陈广胜）   
        b. DeFiBus&EventMesh的发展建议（SIG成员）
4. 技术分享 （5~10 min）  
        a. 预计的其他同学分享。



#### 会议纪要

1. 刘建刚  
   就职于平安  

   

   **需求：**  
   ● 基于EDA来做服务编排，事件协调  
   ● 基于EDA来做分布式事务
   
   
           
   **提问：**  
   ● 同步调用实现方式？  
   defibus同步/异步底层都是通过MQ来实现的  

   ● defibus是基于rocketmq的那个版本进行开发的？  
   defibus是基于rocketMq 的4.X版本进行定制开发  

   ● rokcetmq原生的监控不完善，defibus在这方面的增强是否有开源计划？  
   暂时没有  

   

   **关于平安目前微服务使用现状**  
   ● servicemesh 落地情况（暂未落地）  
   ● 分布式运行时，也在调研dapr  
   ● 有事件治理方面诉求  
   ● 平安目前微服务使用情况主要是基于dubbo/spring cloud来实现  

   

2. 杨哲  
   就职于智能制造企业，目前主要关注企业数据中台建设  

   

   **需求：**  
   ● 关注服务编排，限流熔断，监控告警  

   

   **提问：**  
   ● 关于defibus&eventmesh的开源代码使用问题  
           demo跑不起来，代码缺少注释  
           架构有点模糊
           文档方面完善，比如代码结构介绍，特性介绍，运维介绍

   ● eventmesh 和 defibus未来项目规划  

   

   **建议：**  

   找几个项目亮点或者特性，重点投入，吸引更多的开发者参与进来。  

   

3. 沙加  

   **建议：**  

   事件接入可以先用cloudevents，事件处理参考下azure的eventgrid，事件需要有个schema registry，用来解偶为事件处理做准备。基于rmq的事务支持本地和分布式两种事务模型。最后，也是最主要的是控制面需要抽象下，类似istio