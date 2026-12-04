# Skills Sources

本文件用于记录外部收录及二次开发的 AI Skills 的原始来源、版权许可和修改记录。

## 1. 收录原则

- 优先收录有明确开源许可证的 Skills。
- 尊重原作者版权和署名要求。
- 不收录来源不明、版权不清晰的内容。
- 收录前检查 SKILL.md、脚本及外部依赖。
- 不直接运行未经检查的脚本。

## 2. 来源登记表

| Skill 名称 | 原作者 | 原始仓库链接 | 参考/Fork 仓库 | License | 收录日期 | 修改情况 |
|---|---|---|---|---|---|---|
| Creator Buddy | SpaceZephyr | https://github.com/SpaceZephyr/creator-buddy | https://github.com/hwu8633-sketch/my-ai | 上游 README 声明 MIT；仓库未发现独立 LICENSE 文件，许可文本未单独核验 | 2026-12-03 | 完整收录 138 个文件；保留目录结构及 13 个可执行文件权限，未修改上游文件内容 |
| Personal IP Visual Designer | 未知（用户提供的第三方 PDF） | 用户提供文件：【1114】不露脸如何设计个人IP｜配套提示词.pdf | 本仓库 skills/original/content-creation/personal-ip-visual-design/ | 第三方资料授权及原始许可未知；本仓库仅记录其为参考来源，不声明拥有原资料版权 | 2026-12-03 | 重新组织为独立工作流、原创说明和参考手册；未逐字复制原文；仅吸收通用设计方法，来源授权未核实 |

## 3. 修改记录

| Skill 名称 | 修改日期 | 修改内容 | 修改人 |
|---|---|---|---|
| Creator Buddy | 2026-12-03 | 原样迁移至个人 Skills 总仓库；仅新增总仓库索引和来源记录 | 仓库维护者 |
| Personal IP Visual Designer | 2026-12-04 | 根据用户确认的新提示词重构主 Skill，明确真人转 IP、14 张视觉全案和 GIF 三个模块；补充执行顺序、角色一致性、配色校验、交付清单与质量验收 | 仓库维护者 |

## 4. License 说明

- MIT：通常允许使用、修改和再分发，但需保留版权和许可声明。
- Apache-2.0：允许使用、修改和再分发，并包含专利授权等条款。
- GPL：再分发衍生作品时通常需要遵守相应的开源义务。
- 未声明 License：不能默认视为可以自由复制、修改和再发布。

具体使用和分发要求以原始许可证文本为准。对于 Creator Buddy，README 声明 MIT，但仓库中未发现独立 LICENSE 文件，因此此处如实标记，未自行补写许可证文本。

## 5. 收录检查清单

每次收录外部 Skill 时，检查：

- [x] 已确认原始仓库和作者
- [x] 已保存原始链接及 Fork 链接
- [x] 已记录 README 中的 License 声明及核验限制
- [x] 已记录收录日期
- [x] 已保存 SKILL.md、references、scripts、agents、assets、tests 等源文件
- [ ] 已人工检查并测试脚本和外部依赖
- [x] 已记录是否修改
- [x] 已更新 SKILLS-INDEX.md
