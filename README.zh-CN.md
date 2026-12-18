# PCE 接口规格（中文说明）

> 副题：一个 PCE 需要操作系统提供什么

> RFC v0.1 草案 · 欢迎提 issue 讨论 · Mirror Project · [mirrorpce.com](https://mirrorpce.com)

## PCE 是什么

**PCE——个人认知外骨骼（Personal Cognitive Exoskeleton）**：一个替你做事的 AI，
你的数据留在你自己的手机里，它对你的东西做过什么，你都看得到。

**站位**：我们不是操作系统，也不是又一个 Agent 平台。PCE 不与 OS 争位、
不与 Agent 争位、不与云争位——它只站在用户身边。它与你已经在用的工具并肩工作。
**强化一切，取代无物。** 判据只有一条：主权和记忆归用户。

## 六判据

① 用户拥有 ② 能在手机上跑 ③ 记得你说过的话 ④ 看得见的隐私 ⑤ 跨生态中立
⑥ **跑在你已有的硬件上**——Android 12 或更新，你已有的手机。

## 形态

Android 手机。

## 关联仓库与三层授权边界

- **极窄接口契约（[`MirrorPCE/router-api`](https://github.com/MirrorPCE/router-api) 与 [`MirrorPCE/Mirror-Sash`](https://github.com/MirrorPCE/Mirror-Sash)）**：公开 `MirrorRouter` / `MirrorPilot` / `MirrorSashController` 接口、4 份 JSON Schema、安全分级与 `ChatSurf` 原地闭眼防截屏不变量，以及开源兜底实现，单独采用 **Apache License 2.0**（确保接口透明、不锁死生态）。
- **参考实现 · 镜·始（Mirror Origin，代号·卡瓦格博）**：源码公开的 Android 应用，个人免费使用，商用须经书面同意（`PolyForm Noncommercial 1.0.0` + 补充说明，商用联系 `contact@mirrorpce.com`；用户记忆与数据导出格式规范采用 **`CC BY 4.0`**，不限第三方软件兼容导入）。卡瓦格博是梅里雪山无人可登顶的神山，我们以此名致敬——一位守护者，**只为渡你入 AI 新时代**。
- **配套闭源三核引擎（`Mirror-Router` + `Mirror-Pilot` + `Mirror-Sash`）**：由 **JadeAurum（玉可金）** 独立持有并永久闭源，已授权官方 **镜·始** 配套沿用，不对外发放免费二进制 SDK。

详细规格见 [SPEC.md](SPEC.md)（英文）及对话式上网与推窗安全规格 [CHATSURF_AND_SASH_SPEC_v1_0.zh-CN.md](CHATSURF_AND_SASH_SPEC_v1_0.zh-CN.md)（[English](CHATSURF_AND_SASH_SPEC_v1_0.md)）。架构规格文本许可（CC BY-NC 4.0，非商用）见 [LICENSE.md](LICENSE.md)。
