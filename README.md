# today-launch-readiness-auditor

```yaml
skill: launch-readiness-auditor
repo: https://github.com/AlibabaDamo888/today-launch-readiness-auditor
for: Today (todayai.cn) local skill
category: marketing
what: "发布就绪审计：一次只跑一个 RAMP 剖面（发布前 / 执行中 / 发布后），按清单判定能不能往下走，给报告与结论。"
use_when:
  - "发布前问「准备好了吗」"
  - "发布执行中查漏"
  - "发布后复盘效果"
not_for:
  - "记录发布进度"
  - "跑发布当天流程"
triggers:
  - "我们准备好发布了吗"
  - "发布前查一遍"
  - "发布复盘"
  - "发布有没有漏洞"
skill_path: ~/.today/skills/user/launch-readiness-auditor/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-launch-readiness-auditor.git ~/.today/skills/user/launch-readiness-auditor
commands:
  - "读 references/upstream-skill.md 的完整流程（aaron-he-zhu/aaron-marketing-skills）"
input: "发布计划与相关进度材料"
output: "分项审计表 + 放行结论"
runtime: "纯提示词"
upstream: https://github.com/aaron-he-zhu/aaron-marketing-skills
upstream_stars: "3330"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)（2026-12-28：3330 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-launch-readiness-auditor.git ~/.today/skills/user/launch-readiness-auditor
```

「按 RAMP 做一个发布前审计，告诉我能不能发」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/auditor-runbook.md
references/auditor-runtime.md
references/measurement-protocol.md
references/ramp-benchmark.md
references/runtime-invocation.md
references/scoring-semantics.md
references/upstream-skill.md
```

## 致谢

- 上游：[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
