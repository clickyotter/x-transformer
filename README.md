# X Transformer · 推荐系统阅读指南

想理解 For You 信息流如何从大量候选缩小为一页结果，可以先跟一次请求，再看模型。

[原项目](https://github.com/xai-org/x-algorithm) · [原版 README](README.upstream.md) · [许可文件](LICENSE) · [返回 ClickyOtter 项目目录](https://clickyotter.github.io/#archive)

> 这是 [clickyotter/x-transformer](https://github.com/clickyotter/x-transformer) 的个人 Fork，来源为 **xai-org/x-algorithm**。本页只介绍这个快照，原项目的贡献者、署名与许可说明保留在原版文档中。

## 从哪里开始

从 [Home Mixer](home-mixer/) 入手，找出请求、候选获取、打分和筛选之间的数据边界。

## 沿着代码阅读

对照 [Thunder](thunder/) 和 [Phoenix](phoenix/)，区分关注网络中的候选与网络外检索。再读 [Candidate Pipeline](candidate-pipeline/)，了解各阶段如何组合。

## 使用边界

阅读时区分模型的预测与后续业务筛选。这个快照只能说明代码中展示的结构，无法还原线上参数、训练数据或某条内容的实际分发原因。

## 版本与反馈

本导读对照 [快照 aaa167b](https://github.com/clickyotter/x-transformer/tree/aaa167b3de8a674587c53545a43c90eaad360010) 编写。反馈时请注明所读版本和具体路径。涉及原项目的行为，请先到[上游](https://github.com/xai-org/x-algorithm) 核对当前实现与贡献流程。
