---
id: "603aaf81-81a1-485a-9e53-e091f50e79b2"
title: "tdid_not_ready 排障：lane 代理白名单漏放行主 JS CDN 域"
description: "记录 _TDID 为 undefined 的已验证根因（lane 白名单缺 static.d.gtimg.com）、单路 45 秒就绪证据、跨会话共用文件干扰与回退状态，含复核顺序。"
status: "active"
created_at: "2026-11-18T09:48:01.425Z"
updated_at: "2026-11-18T09:48:01.425Z"
content_hash: "cf6434b160644e1d91d9686811660e2c3cf4e9828e23e4f6bf68be7fa780b012"
source_paths:
  - "tmp/_lane-proxy.mjs"
  - "tmp/_proto-loop.mjs"
  - "loop-out.log"
session_ids:
  - "mnemon-run-v1-cfedea7b-ebbb-4e20-ba9f-a28b360b3a4a"
memory_body_ids:
  []
---

# tdid_not_ready 排障记录：lane 代理白名单与跨会话干扰（2026-11-18）

## 背景与症状

批量注册循环 `tmp/_proto-loop.mjs` 在 Edge 内取设备指纹时全线失败，日志刷 `tdid_not_ready lane=R1-N got=undefined`，`minted 0`。同期 `edge_spawn` 显示 8 个 Edge 都有 pid，说明不是启动失败，而是页面里 `window._TDID` 始终为 undefined。

## 已验证的硬证据

1. **页面空壳**：单实例 CDP 轮询 36 秒，`readyState=complete`、title=`miora.design`，但 `body.innerHTML` 只有 3673 字节（正常 11408），`scripts` 与 `resources` 均为空 —— 主文档到了，子资源全没到。
2. **白名单漏了主 JS 域**：正常页面加载的入口脚本是
   `https://static.d.gtimg.com/miora/4c9bcf32/assets/js/index-DthRwEfs.js`，
   而 `tmp/_lane-proxy.mjs` 的默认放行只有 `miora.design,turingfraud.net`。
3. **对照实验**：通过 lane 访问 `static.d.gtimg.com` → `curl: (56) CONNECT tunnel failed, response 403`；直连 → `200`、`size=185339`。补白名单后手动起 lane 复测 → `http=200 size=185339`。
4. **补白名单后单路可通**：同参数单实例跑到第 45 秒出现 `TDID=object`，资源列表含 `tdid-encode.min.js`、`sdk-NUj5XcZy.js`、`app-bootstrap-B9ki1otz.js` 等 16 项，`state: 4391|scripts=12|tdid=object`。
5. **两套代理账号都能正常取页面**（HTTP 200 / SIZE 11408 / script=true / tdid=true），排除网络与账号维度。

## 有效结论

- **lane 代理白名单必须包含 `static.d.gtimg.com`**（主 JS 与 vendor chunk 的 CDN 域），否则页面必然是空壳，`_TDID` 永远不存在。仅放行 `miora.design` 与 `turingfraud.net` 不够。
- 单 lane 冷启动到 `_TDID` 就绪约需 45 秒（16 个资源串行加载），45 秒窗口处于临界；延长到 75/120 秒没有坏处，但**不是**根因。
- 页面加载完整时，DOM 长度应在 1 万字节量级、scripts ≥ 10；`len=3673 + scripts=0` 就是白名单拦截的判别特征。

## 未证实 / 已撤回的假设

以下假设在本轮被提出后又被推翻，**不要当结论复用**：

- 窗口尺寸 `--window-size=970,1400` 恰好等于屏幕宽度被判 occluded —— 屏幕实测 970x1920，改 900x1200 后仍失败；无法与并发干扰分离。
- 错峰启动、降低并发、CPU/磁盘资源不足 —— 资源实测 CPU 10%/16 核/14GB 空闲/队列 0，不成立。
- 国家轮换、账号差异 —— 对照已排除。

## 决定性干扰：另一个会话同时在验证

用户明确说明「使用原来的版本就行了，太多错误是因为另一个会话在进行验证」。同一台机器上另一个会话在同时起 Edge、占用代理端口段、跑同一批文件，导致：

- 单路测 45 秒成功、10 路全挂，无法区分是并发缺陷还是对端抢占；
- `edge_spawn` 曾完全不打印，是循环根本没进入 spawn 段；
- 保活任务 `MioraLoopGuard` 被外部删除。

**教训：在共享机器上做 A/B 之前，先确认没有第二个会话在跑同一目标；否则任何对照都不成立。**

## 共用文件风险（重要）

本轮修改过两个**跨会话共用**文件：`tmp/_proto-loop.mjs`（窗口参数、错峰、等待窗口）与 `tmp/_lane-proxy.mjs`（白名单）。改动可能污染另一个会话正在验证的配置。已执行的回退：

| 项 | 回退值 |
| --- | --- |
| window-position | `0,0` |
| window-size | `970,1400` |
| TDID 等待窗口 | `45000` |
| 错峰启动 | 已移除 |

白名单新增项（`static.d.gtimg.com` 等）**保留**，因为它有 403 vs 200 的直接证据支撑。

## 复核步骤（下次接手按此顺序）

1. 先确认无第二个会话：查 Edge 进程数、lane 端口段（18700-18713 与 18740）、`loop=?`。
2. 起单个 lane，直接 `curl` 目标主 JS 域，期望 200 且 size ≈ 185KB；403 CONNECT 即白名单问题。
3. 单实例开 Edge 轮询 `_TDID` 至 60 秒，确认 `tdid=object` 与 scripts ≥ 10。
4. 只有第 3 步通过后再恢复多 lane；此时若仍失败，才谈并发因素。

来源：`tmp/_lane-proxy.mjs`、`tmp/_proto-loop.mjs`、`loop-out.log`、`tmp/_diag5.mjs`（会话内诊断脚本）。
