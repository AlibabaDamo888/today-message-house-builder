# today-message-house-builder

```yaml
skill: message-house-builder
repo: https://github.com/AlibabaDamo888/today-message-house-builder
for: Today (todayai.cn) local skill
category: marketing
what: "从定位画布搭信息屋：一句话定位、标语、三根价值支柱、分人群的证据点（标实测/用户提供/待补），外加 PR-FAQ 叙述骨架与分渠道说法。"
use_when:
  - "发布前要统一对外说法"
  - "要写 PR-FAQ"
  - "不同渠道各说各的"
not_for:
  - "选定位（用 positioning-mapper）"
  - "写广告素材"
triggers:
  - "搭个信息屋"
  - "写个 PR-FAQ"
  - "发布要说的核心话是什么"
  - "列三根价值支柱"
skill_path: ~/.today/skills/user/message-house-builder/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-message-house-builder.git ~/.today/skills/user/message-house-builder
commands:
  - "读 references/upstream-skill.md 的完整流程（aaron-he-zhu/aaron-marketing-skills）"
input: "定位画布、产品与人群资料"
output: "信息屋 + PR-FAQ 骨架 + 渠道说法"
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
git clone https://github.com/AlibabaDamo888/today-message-house-builder.git ~/.today/skills/user/message-house-builder
```

「从我们的定位画布搭一个信息屋，再附 PR-FAQ」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/ramp-benchmark.md
references/skill-contract.md
references/upstream-skill.md
```

## 致谢

- 上游：[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
