---
id: "2d3cefdc-24db-4e7e-9ca5-66965b2192cd"
title: "失效卡密售后包：微软接口取证与定时刷新流程"
description: "失效卡密必须用微软 token 接口 invalid_grant 取证、4 段原文格式打包、按缓存+快照持续定时刷新；含计划任务排障与「注册失败≠卡密失效」口径。"
status: "active"
created_at: "2026-11-18T10:55:53.271Z"
updated_at: "2026-11-18T10:55:53.271Z"
content_hash: "a71db05b66e217ece1f53a7ae55b695e479b53093ad3fe33ac871862db45ab95"
source_paths:
  - "tmp/proto-failed.txt"
  - "tmp/_proto-loop.mjs"
session_ids:
  - "mnemon-run-v1-baee12ca-c473-4ce7-ba1a-03ebfbee9722"
memory_body_ids:
  []
---

# 失效卡密（售后）取证与持续刷新流程（2026-11-18）

## 适用范围

批量注册流水线（`tmp/_proto-loop.mjs`）里被判失败的卡密，需要以「可换货」的售后包交付给上游，并且**持续更新**（用户原话：「失效卡密是要一直更新！你懂吗？」）。本记录只保留可复用的取证口径与流程，不记录当日数量。

## 取证口径（关键）

- **注册日志里的 `MS_FAIL` 不是失效证明**，它只是本脚本自己的分类，对方可以推说脚本写错。
- 必须**逐个调用微软 token 接口**（refresh_token 换 access_token），以返回 `invalid_grant` 作为失效判定——这是微软侧的权威结论。
- 实测证据：当日失败台账 159 条，逐个调用后 159/159 全部 `invalid_grant`，说明「注册失败」与「卡密失效」确实是两件事，不能混为一谈。
- 反向也成立：失败台账里出现过、但后来注册成功的账号要先排除，不能算失效。

## 售后包结构（5 文件思路，4 个必交付）

| 文件 | 作用 |
| --- | --- |
| `1-失效卡密原文.txt` | **保持与原始卡密文件完全一致的 4 段格式**（`email----x----refreshToken----clientId`），对方可直接拿去换货，不用重排 |
| `2-失效明细.csv` | 每个卡密的微软原始错误（`invalid_grant` 等） |
| `3-统计.json` | 数量与校验方法 |
| `4-README.txt` | 售后话术 + 复验命令，对方不认时当场跑给他看 |

README 要明确写清「与 miora 风控无关 / 与代理 IP 无关 / 与脚本无关」，堵住推诿路径。

## 持续刷新机制

- 输入：失败台账 `tmp/proto-failed.txt`，先排除「失败过但后来成功」的账号。
- 对新增候选逐个实测微软接口；已验证结果写入 `_dead-cache.json`，下次跳过，避免重复调用。
- 输出：桌面 `miora失效卡密-最新`（每次覆盖）+ `miora失效卡密-快照-<日期>-<时间>`（历史存档）。
- 定时任务：Windows 计划任务 `MioraDeadCardRefresh`（每 10 分钟，SYSTEM 权限）。
- 分类统计：确认失效 / 仍有效可重跑 / 待复核 / 无卡密行。

## 排障记录

- 计划任务「手动触发后日志为空、目录没更新」不等于没执行：脚本内部有缓存命中路径（本次待验 0），会直接重写目录。判断执行成功要看 `Last Result` 与最新目录的写入时间，而不是看日志有没有新行。
- 注册循环侧的低产出（如 `live 11/14` 但 `minted 1`）在共用机器上有第二会话干扰时无法单独归因，详见 [tdid_not_ready 排障记录](<documents/active/tdid-not-ready-lane-js-cdn-603aaf81.md>)。

## 来源

`tmp/proto-failed.txt`、`tmp/_proto-loop.mjs`、桌面交付目录 `miora失效卡密-*`、计划任务 `MioraDeadCardRefresh`。
