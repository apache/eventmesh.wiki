## Meeting Arrangement

Dear eventmesh community members, we'll get the SIG online meeting kick off for discussing the development progress and problems of the community. The meeting will be held every two weeks, the address and the summary of the meeting will be written below.We are looking forward to your participation.

会议主题：Apache EventMesh会议
会议时间：2021/09/24 17:00-18:00 (GMT+08:00) 中国标准时间 - 北京

会议链接：
https://meeting.tencent.com/dm/SUZBxJRh17d7

议题：
当前社区各项特性进展：
1.SchemaRegistry 服务端实现代码已经合入，还需补充schema兼容性的实现
2.OpenTelemetry http trace对接Zipkin代码提交，review
3.CloudEvents集成，目前支持openmessaging转cloudevents，代码已经合入，还需SDK端支持CloudEvents
4.Admin模块集成，支持create topic接口实现，代码已提交，review
5.Event Streaming方案设计与跟进
6.EventMesh文档与实现原理解析，编写中

1.3.0版本特性规划：
1.支持CloudEvents协议
2.支持OpenTelemetry集成，metrics可对接Prometheus，trace可对接Zipkin
3.支持OpenSchema集成，对接SchemaRegistry
4.现有功能点的整合与优化
......

相关注意事项：
提交代码贡献时，需要注意LICENSE检查，目前依赖gradle插件，在提交特性前可执行checkLicense任务，对新增的依赖进行license检查