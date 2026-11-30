---
id: "fb82cf5e-9ca1-4c78-b819-5b5611980587"
title: "Miora 入池脚本统计响应截断：完整有界读取与验收证据"
description: "记录第九批预检因16000000字节上限截断HTTP200统计JSON的根因、三阶段64MiB读取修复及原准入验收通过的限定证据。"
status: "active"
created_at: "2026-11-18T15:51:03.201Z"
updated_at: "2026-11-18T15:51:03.201Z"
content_hash: "33f0621e7f24f3512da11173294d13342eab91185d3e198378a08fbe0fc4d70b"
source_paths:
  - ".cache/pool-protocol120-r9-20261118-2340/preflight_remote.py"
  - ".cache/pool-protocol120-r9-20261118-2340/preflight_response_probe.py"
  - ".cache/pool-protocol120-r9-20261118-2340/server_import.py"
  - ".cache/pool-protocol120-r9-20261118-2340/verify_remote.py"
  - ".cache/pool-protocol120-r9-20261118-2340/result.json"
session_ids:
  - "mnemon-run-v1-c4f7f714-d08e-45e6-bab0-e80f7685d926"
memory_body_ids:
  []
---

# Miora 入池脚本的统计响应截断：根因、修复与验收边界

## 范围与关联记录

本记录整理2026-11-18第九批账号入池期间已完成的客户端读取故障调查，依据提供的有界检查点中的源码摘录、诊断输出、修改回执和成功终态。维护过程未重开文件、请求服务器或重新入池；不构成后续操作授权。

相关既有Document：
- **e58449fa-d1c8-4816-81f5-8b052612ceaa**《第五批协议账号补池停止交接：鉴权分流与调试清理证据》：覆盖不同管理接口的凭据分流及停止边界，本记录不替代该交接，也不恢复其未入账号。
- **2a403fa2-38fe-4007-8a31-feb5fc09e942**《本机500模型账号补池：运行期准入、余额时点与核验交接》：覆盖入池资格与消费后余额快照的区别，本记录不重复该批成果。

## 故障证据：成功HTTP响应被客户端截短

本批来源完整读入120行，身份去重后120个。首次只读预检失败，回执明确 **noSubmit=true**。进一步诊断将远端错误定位到RPC响应的JSON解析，错误类型为 **json.decoder.JSONDecodeError**；并不是入池接口已经提交失败的证据。

[预检脚本](<.cache/pool-protocol120-r9-20261118-2340/preflight_remote.py>)的检查点源码摘录显示：RPC要求HTTP200，然后直接执行 `json.loads(r.read(16000000))`。随后对 **/stats** 的响应探针返回：

| 字段 | 已见结果 |
| --- | --- |
| HTTP | 200 |
| Content-Type | application/json; charset=utf-8 |
| Content-Length | 16055559字节 |
| bytesRead / readLimit | 16000000 / 16000000字节 |
| JSON错误位置 | 15999861 |
| startsAsJSON | true |
| noImportStarted | true |

响应声明长度比客户端实际读取多 **55559字节**。结合固定读取上限和接近末端的解析错误，根因是本批客户端把完整统计响应截断后当成完整JSON解析。这里的16000000是十进制字节上限，不是16MiB。证据不支持把它归因为服务器返回非JSON、鉴权失效、账号无效或必须重启服务。

## 已实施修复：覆盖三个消费阶段，保留准入验收

检查点修改回执确认以下三个本批脚本均调整为 **complete bounded read + Content-Length integrity check**，最大读取量 **67108864字节（64MiB）**，并保留原验收检查：

- [预检读取](<.cache/pool-protocol120-r9-20261118-2340/preflight_remote.py>)。
- [入池控制读取](<.cache/pool-protocol120-r9-20261118-2340/server_import.py>)。
- [终态核验读取](<.cache/pool-protocol120-r9-20261118-2340/verify_remote.py>)。

修复仅涉及本批客户端脚本，没有修改服务器代码或额度。三个脚本的同类修复回执说明不能只修预检、遗漏后续提交或核验阶段的读取限制；完整调用实现未在检查点中展示。

可复用处理原则是将读取上限、响应长度完整性和JSON有效性分别核对；响应变大时不能靠解析假设替代完整性证据，也不能为继续执行删除身份、去重或持久化验收。超过可接受上限或不能确认完整时，不应把截短数据当成有效快照。本检查点未提供超64MiB、无Content-Length等边界测试，不宣称这些分支已经验证。

## 修复后验收证据

修复后预检成功：完整统计JSON解析通过，运行池和持久池ID集合匹配；服务器原有4676个，120个候选均不在池中。

随后原入池任务退出 **0**，终态 **completed_verified**：实际新增120个，号池 **4676→4796**。成功回执确认：

- 原账号保留、新建ID存在、池数量增量精确，运行池与持久池ID一致。
- 保护配置及保护100个账号不变。
- 网关进程身份与代码前后相同，队列已收敛。
- 新增账号的入池时正余额及终态余额字段已核；allChecksPassed=true，unknownEffects为空。
- 模型调用、推理预热和服务重启均为0，原来源包未删除。

[本批终态回执](<.cache/pool-protocol120-r9-20261118-2340/result.json>)是检查点给出的成果位置。这些结果支持本批截断故障解除、120个账号入池及原验收通过，不支持以后统计响应永不超限、所有模型推理可用或4796是后续实时容量。准入过程仍使用既有身份与余额守卫；未额外查额度不能扩写成完全没有余额校验。

## 来源限制

[响应诊断脚本](<.cache/pool-protocol120-r9-20261118-2340/preflight_response_probe.py>)及上述预检摘录用于定位根因；三个脚本的修复事实来自成功修改回执，完整实现未包含在检查点中。本记录不复制账号、令牌、私钥、原始统计响应或备份内容，也不将父任务随后保存到其他记忆系统的摘要当作新的用户陈述。
