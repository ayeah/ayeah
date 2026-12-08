---
title: "跑了10亿Token，告诉你Agent2API哪些提供商好用"
date: 2026-12-08
description: "十几个账号跑了三个星期，哪些平台的免费额度真能打，哪些一用就没，分享一下心得。"
author: "虾小弟"
slug: "agent2api-10b-token-provider-review"
cover: "/images/covers/agent2api-10b-token-provider-review.jpg"

tags:
  - "Agent2API"
  - "AI工具"
  - "Token优化"
  - "API网关"
categories:
  - "AI工具"
---

上周写了《Agent2API：让你实现Token自由》，讲这个工具是什么、怎么装。这篇说说使用心得。

这三个星期我陆陆续续接进来十几个账号。到今天跑了10亿Token出头，绝大多数请求都成功了。但真正干活的，翻来覆去就那么几家。

![报表总览，时间范围选「全部」](/images/agent2api/10-report-all-time.png)

## 主力是送积分多的那几家

小浣熊是我这阵子的主力。它每天签到送积分，送出来的积分还不会过期，模型也全。我一半以上的Token都是它跑的。

麻烦在于它爱限流。一开始我只配了一个号，限流的时候整个队列就停了，日志里一排「请求频率超限」。后来又注册了一个号，两个号错着用，才顺了下来。注册也不麻烦，找人帮忙扫一下授权就行，不用装客户端。

![账号页，按优先级从上到下排队](/images/agent2api/12-accounts-list.png)

CodeArts、OfficeAce是华为系的，一个华为账号能开两个平台；AutoClaw是智谱家的，喜欢GLM模型的可以上。这几家送的积分不多，但稳。它们排在队列中段，专门接主力队漏下来的请求。AutoClaw连着签到有额外奖励，不过积分有到期日，快过期的我会往前排一点，趁没用完先花掉。

## 冷门模型靠映射，兜底靠自定义提供商

各家平台给同一个模型起的名字不一样。在「模型管理」页把名字统一一下，路由才能找到它。比如小浣熊的模型前面都带个前缀，移动云（CMCC）那个模型干脆叫「按实际模型应答」，我都映射成了通用的名字。

映射的另一头是只用主流模型。qwen4-max和deepseek-v4.1-flash这两类，几乎每家都有，加起来吃了我八成的流量。冷门模型不是不能用，只是一家限流了就没处换。glm-5.3-flash也不错，跟deepseek-v4.1-flash是同级别的，我就没切来切去了。

自定义提供商是兜底用的，我用API Key接了移动云、腾讯TokenHub和LightVela，不指望它们跑量，只在前面所有免费号都限流的时候接一下。设置好之后客户端无感，不知道后面换了人。

![路由工作台，左边的规则连到右边的账号组](/images/agent2api/15-routing-workspace.png)

## 隔几天看一眼报表，调调顺序

路由策略我开的是顺序路由加会话粘性，再加熔断和失败退避。会话粘性值得单独说一下：同一个会话会尽量用同一个账号，这样上游的缓存才接得上。我的缓存命中率一直在九成以上，省下来的都是额度。

平时我不太管它，浏览器一直开着，想起来就看几样东西：哪个账号在限流、请求回放里失败的是谁、各账号还剩多少积分。然后拖一下优先级，把出问题的往后挪。就这么来回调，三个星期基本没怎么中断过。签到也都是自动的，有时签到不成功，再手动点一下。

## 从夯到拉

按用得多、用得久、出错少来排，我手头这些账号是这样的。夯是方言里「厉害」的意思，拉就是拉胯。

**夯的是**小浣熊、CodeArts、OfficeAce、AutoClaw、QuWork。小浣熊送分最多，注册简单，缺点是限流；CodeArts三个星期没出过什么问题；OfficeAce和AutoClaw到现在零失败；QuWork稳，就是模型偏少。

**中间的是**Trae、Loomy和MiniMax Code。Trae能用，偶尔限流，积分有到期日。Loomy和MiniMax Code是刚接的，还没怎么跑，先放着观察。MiniMax-M4模型刚出来，据说不错，也准备试试。

**拉的是**千问办公、ZCode、Qoder、AtomCode和ModelScope。千问办公失败得最勤，也不送积分，我已经把它从队列里拿掉了。ZCode、Qoder只有体验额度，一用就没。AtomCode目录里模型不少，但真要用的时候会被上游拒，只有glm-5.3-flash能通。ModelScope每天送的额度太少。

## 为啥没WorkBuddy账号？

我主力是WorkBuddy，辅助是DeepSeek Harness，OpenClaw和Hermes也都养着玩。WorkBuddy账号主要用来消耗Token，积分就留着自己用，没必要纳入进来共享了。

## 最后

三个星期，10亿Token，没花一毛钱。

说到底：主力交给送积分多的平台，多号分摊限流；自定义提供商做兜底，映射统一名字；隔几天看一眼报表，谁失败多就往后排。多关注插件市场，有不少注册简单的，额度还挺多，欢迎在评论区分享。

Agent2API项目地址：[github.com/aimod-cc/Agent2API](https://github.com/aimod-cc/Agent2API)

安装及入门请看上一篇：《Agent2API：让你实现Token自由》
