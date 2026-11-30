---
id: "e58449fa-d1c8-4816-81f5-8b052612ceaa"
title: "第五批协议账号补池停止交接：鉴权分流与调试清理证据"
description: "记录2026-11-18第五批232/254入池后的停止边界、状态口凭据误用、无完整动作回执的只读核对及9229监听关闭证据；不授权恢复操作。"
status: "active"
created_at: "2026-11-18T08:56:07.291Z"
updated_at: "2026-11-18T08:56:07.291Z"
content_hash: "22e4fa3f5411da8e7631bf311c8eb449287696e16fe956853f33c033e3c6496e"
source_paths:
  - "research/pool-protocol254-r5-20261118-1607/RESULT.md"
  - ".cache/pool-r5-finish45-20261118-1630/preflight_remote.py"
  - ".cache/pool-protocol254-r5-20261118-1607/server_import.py"
  - ".cache/pool-r5-all-pending-20261118/pending_import_remote.py"
session_ids:
  - "mnemon-run-v1-7058d2d8-b91d-48fb-91bb-96bf5c27d7b1"
memory_body_ids:
  []
---

# 第五批协议账号补池停止交接：鉴权分流、失败回读与调试清理

## 范围与关联

本记录只整理2026-11-18已完成检查点中可见的工具读回、控制脚本源码片段及用户停止决定；没有重新读取源文件、运行补池或操作服务器。下述数字均为当时快照，不代表当前池大小、持续余额或新的操作授权。

关联既有Document：**2a403fa2-38fe-4007-8a31-feb5fc09e942**（本机500模型账号补池：运行期准入、余额时点与核验交接）。该文档覆盖另一批的运行期准入及余额验收，本记录补充第五批中止操作的鉴权错误、无完整动作回执和调试通道收口证据，不重复其500账号交付。

## 已确认的收口状态

- 检查点的本窗口证据摘要记录：2026-11-18 16:32:33（UTC+8）后续补池新增23，池4161→4184，目标45中23 admitted、22 credit_not_ready，状态为 partial_verified。
- 2026-11-18 16:51:03（UTC+8；原回执08:51:03Z）只读终态返回池4184，仍缺源包第233–254行，共22个。因此第五批254个的收口为232已入、22未入，不是全批完成。
- 同次终态返回网关服务 active、MainPID=66305，debugListeners为空，sourceHashMismatches为空。该PID只用于此快照身份核对，不能作为日后固定操作目标。
- 用户明确要求结束并关闭通道；父任务随后停止追加和重试。未入22个不是后续自动执行清单，恢复操作需新的明确授权。
- 此处没有完整的终态逐号余额或全部运行期字段证据；不能把232入池扩写为232个持续正余额、全部模型调用成功或整套原验证器通过。

## 1. 预检失败：不同接口必须使用各自凭据

[已有预检脚本:6–12](<.cache/pool-r5-finish45-20261118-1630/preflight_remote.py#L6-L12>)可见：同一内部入口的 /stats 使用管理凭据，/admin/enroll/status 使用入池凭据。另一个[已用导入脚本:13–19](<.cache/pool-protocol254-r5-20261118-1607/server_import.py#L13-L19>)也按接口选择凭据。

失败的[待同步导入控制脚本:5–17](<.cache/pool-r5-all-pending-20261118/pending_import_remote.py#L5-L17>)却以 management('/admin/enroll/status')发起状态预检。可见失败回执定位为 queue_status/AssertionError，且 signalSent=false、stateWritten=false、sourcePackageSHAUnchanged=true。对照源码支持“该状态口使用了错误类型的凭据”，不能由此推导接口不可用或需要放松鉴权；该回执没有给出具体HTTP状态码。

后续控制脚本修正回执确认 correctInterfaceSecretsBound=true，permissionPolicyUnchanged=true，noAccountOrPoolFilesTouched=true。这只是修正本批客户端接口鉴权选择的证据，不是账号追加成功证明。凭据值不得写入文档或回执公开件。

## 2. 无完整动作回执：先确认真实效果，不能自动重放

后续后台任务完成但返回宿主exit1/clientExit2，内部结果为 needs_readback / no_complete_action_receipt，verifiedTarget=false，没有完整运行期提交回执。失败或传输中断本身既不证明已提交，也不证明远端没有任何作用。

该任务的外层回执记录 inspectorListenerClosed=true、gatewayPIDSame=true、sourceCodeSame=true、newFilesOwnerOnly=true；modelCalls、warmRequests、serviceRestarts、creditClaimAttempts均为0，quotaValuesInvented=false。它还留下了[本批服务器备份](</opt/backups/pool-r5-all-pending-20261118>)及动作目录：存在文件不能当作入池提交已完成。

随后的独立只读终态仍显示池4184且缺同样22个源身份，监听为空、源码哈希无差异。因此可以报告“未见剩余22个入池，通道已关闭”；不能将原失败任务改称成功、推断未知运行期异常根因或为求完整数量直接重放。

备份可能包含账号凭据；这里只保留位置，不复制内容，也不授权用旧池快照覆盖之后产生的新状态。

## 3. 调试清理：目标身份与实际监听证据必须分开

可见清理源码只有在 verifiedTarget 为真且WebSocket仍打开时，才请求目标进程调度 inspector.close()，随后关闭WebSocket并检查监听。这一身份门控有必要：关闭调试口前必须核对真实目标进程，不能只认端口或旧PID。

本次内部字段 closeIssued=false、closeConfirmed=false、inspectorListenerClosed=false，不能声称该内部分支已成功发出关闭命令。外层及后续只读读回却确认无9229监听；所以结论依据实际监听消失，而不是内部动作字段。服务保持运行、未重启，不把关闭调试通道扩大为停业务或重新开启调试进行补池。

## 有界交接原则与证据路径

这次操作的可复用边界是：预检按接口分流凭据且保持权限策略；不完整动作回执先只读核效果；调试清理既核目标身份也核实际监听；收到停止指令后不为达到原数量恢复执行。这里没有提供重开调试、直接改池或领取额度的操作配方。

可追溯路径（本次维护未重开文件）：
- [初批交付报告](<research/pool-protocol254-r5-20261118-1607/RESULT.md>)：初次状态来源，不替代上述16:51停止快照。
- [接口分流预检源码](<.cache/pool-r5-finish45-20261118-1630/preflight_remote.py>)。
- [原导入控制源码](<.cache/pool-protocol254-r5-20261118-1607/server_import.py>)。
- [待同步导入控制源码](<.cache/pool-r5-all-pending-20261118/pending_import_remote.py>)。

最终停止读回、后台任务回执和清理代码摘录仅在提供的检查点中完整或局部可见，未给出独立终态报告路径；保留这一来源限制，不伪造文件出处或填补被裁剪内容。
