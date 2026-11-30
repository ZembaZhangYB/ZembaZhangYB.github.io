---
title: "项目"
description: "实习与项目经历"
ShowToc: false
ShowReadingTime: false
---

## Shopee（深圳）· Data Infra Platform

**大数据平台开发实习生** · 2026.04 – 2026.08 · `Spring Boot` `Kafka` `Redis Stream` `LangChain` `Prometheus`

公司级任务调度平台 Scheduler 的 Web / Agent / CLI 三端开发,支撑千万级任务的唤起、执行与上下游维护。

- **告警模块**:参数化配置通道与条件,经 Kafka 投递消费,Redis 分布式锁保证多实例幂等
- **Agent 端**:建设知识库与知识树,基于 Redis Stream 实现 SSE 流式推送与持久化
- **CLI 端**:实现指令编译链路,输出格式化 envelope 供 Agent 消费
- **稳定性**:Prometheus + Grafana 三端可观测;重构 Flink 任务完成数据热迁移与 HDFS 优化

> 平台获最佳项目奖;Web DAU 1500+、Agent DAU 2000+;日均告警 50+,触达率 97% 且无误告警。

## 爱奇艺（上海）· 智能平台部

**大数据平台开发实习生** · 2025.12 – 2026.04 · `Spring Boot` `Redis` `Neo4j` `Milvus`

Opal 机器学习平台记忆存储模块,为 C 端推荐提供 RAG 能力。

- **降本**:Redis 缓存检索与问答结果,优化 prompt 抑制幻觉,文本 + 图谱双模 RAG
- **知识图谱**:MySQL / Neo4j / Milvus 三库并行,支撑实体查询、语义召回与全文检索,多路召回去重排序
- **溯源**:引用文本块与图节点随回答返回前端,便于接入 RAG 评估

> 日均 token 使用降约 25%;RAGAS 评测下四项指标均优于纯文本 RAG。

## 长城汽车技术中心（上海）· 智能出行域

**数据闭环开发实习生** · 2025.07 – 2025.10 · `Spring Boot` `MyBatis-Plus` `PostgreSQL` `Redis`

数据闭环的问题管理平台与工作流平台,服务自动驾驶算法训练与车载测试报障。

- **问题管理**:设计状态流转机制与多通道通知,状态变更可追溯、责任可定位
- **附件服务**:对接火山云 TOS,按文件大小自适应上传,支持分片重试与断点续传
- **工作流**:任务节点配置与运行日志,支持执行状态追踪

> 降低问题漏处理与跨团队沟通成本;大附件仅重传失败分片。

## 其他

本站:Hugo + PaperMod,GitHub Actions 自动部署,自定义分类筛选与页内检索。
