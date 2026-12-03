# Skills Index

本文件用于统一管理个人 AI Skills 资产，记录来源、分类、适用工具和维护状态。

## 来源类型

| 类型 | 说明 |
|---|---|
| Original | 自己独立创建的 Skill |
| Collected | 从外部收录的 Skill，保留原作者及来源信息 |
| Modified | 基于外部 Skill 修改或二次开发的版本 |

## 功能分类

| 分类 | 目录 | 说明 |
|---|---|---|
| 内容创作 | content-creation | 选题、策划、内容运营 |
| 信息研究 | research | 热点、行业、竞品研究 |
| 视频制作 | video-production | 分镜、拍摄、剪辑 |
| 写作处理 | writing | 文案、文章、润色 |
| 自动化 | automation | 自动化流程、数据处理 |
| 效率工具 | productivity | 知识管理、办公提效 |

## Skills 登记表

| Skill 名称 | 来源类型 | 功能分类 | 适用工具 | 状态 | 备注 |
|---|---|---|---|---|---|
| Creator Buddy | Collected | 内容创作（含研究、视频制作） | Codex / Claude Code / Agent Skills 兼容工具 | 待测试 | 完整收录公众号、小红书、视频制作相关目录；保留上游结构及脚本权限 |
| Personal IP Visual Designer | Original（基于第三方资料独立重构） | 内容创作 | Codex / Claude Code / Agent Skills 兼容工具 | 待测试 | 不露脸个人品牌定位、角色/IP视觉规范、品牌系统、社媒封面及动效规划 |

## 登记规则

1. 每个 Skill 只保存一份。
2. 自己创建的 Skill 放入 `skills/original/`。
3. 外部收录的 Skill 放入 `skills/collected/`。
4. 二次修改的 Skill 放入 `skills/original/`，同时记录原始来源和修改情况。
5. 每新增一个 Skill，都要登记到本索引。
6. 外部收录时必须记录原作者、原始仓库链接、许可证和收录日期。
7. 状态统一使用：待测试、测试中、使用中、已停用。

## 推荐目录结构

```text
skills/
├── original/
│   ├── content-creation/
│   ├── research/
│   ├── video-production/
│   ├── writing/
│   ├── automation/
│   └── productivity/
└── collected/
    ├── content-creation/
    ├── research/
    ├── video-production/
    ├── writing/
    ├── automation/
    └── productivity/
```
