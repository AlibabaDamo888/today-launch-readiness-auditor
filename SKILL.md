---
name: launch-readiness-auditor
description: "发布就绪审计：一次只跑一个 RAMP 剖面（发布前 / 执行中 / 发布后），按清单判定能不能往下走，给报告与结论。用户说「我们准备好发布了吗」时用。"
metadata:
  version: "today.1"
  today:
    category: marketing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# launch-readiness-auditor（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：发布前问「准备好了吗」
- **用**：发布执行中查漏
- **用**：发布后复盘效果
- **不用**：记录发布进度
- **不用**：跑发布当天流程

## 怎么做

1. 先定剖面：发布前（preflight）/ 执行（execution）/ 结果（outcome），不混着评。
2. 按对应清单过：信息、定价、素材、渠道、埋点、客服、回滚与应急预案。
3. 每条给状态（就绪/有风险/缺）和证据；缺证据不算就绪。
4. 给放行结论（放行 / 带风险放行 / 不放行）与下一步。

## 规则

- 不混时间线；一次一个剖面。
- 没证据的项目标「未核实」，不当已通过。
