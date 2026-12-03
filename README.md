# My AI Skills

个人 AI Skills 资产管理库，用于收集、创建、整理和维护适用于 Codex、Claude Code 等 AI 工具的 Skills。

## 项目目标

建立一个长期维护的个人 AI Skills 资源库，实现：

- 自己创建的 Skills 统一管理
- 优秀开源 Skills 收录与归档
- 不同 AI 工具之间的 Skills 复用
- Skill 来源、版权和版本可追溯
- 持续积累个人 AI 工作流与专业能力

## 目录结构

```text
my-ai-skills/
├── README.md
├── SKILLS-INDEX.md
├── SOURCES.md
├── skills/
│   ├── original/             # 自己创建的 Skills
│   │   ├── content-creation/
│   │   ├── research/
│   │   ├── video-production/
│   │   ├── writing/
│   │   ├── automation/
│   │   └── productivity/
│   └── collected/            # 外部收录的 Skills
│       ├── content-creation/
│       ├── research/
│       ├── video-production/
│       ├── writing/
│       ├── automation/
│       └── productivity/
├── templates/                # Skill 模板
└── backups/                  # 备份说明与归档
```

## 来源类型

| 类型 | 说明 |
|---|---|
| Original | 自己独立创建 |
| Collected | 外部收录，保留原始来源 |
| Modified | 基于外部 Skill 修改或二次开发 |

## 功能分类

1. Content Creation：内容创作
2. Research：信息研究
3. Video Production：视频制作
4. Writing：写作处理
5. Automation：自动化
6. Productivity：效率工具

## 管理规范

1. 每个 Skill 只保存一份。
2. 按来源类型和主要功能分类存放。
3. 新增 Skill 时更新 `SKILLS-INDEX.md`。
4. 外部收录必须更新 `SOURCES.md`。
5. 尊重原作者版权和 License。
6. 修改外部 Skill 时保留来源和修改记录。
7. 定期检查 Skill 的有效性和兼容性。

## 使用方式

- Codex：将需要的 Skill 安装到 Codex 支持的 Skills 目录。
- Claude Code：按照 Claude Code 支持的 Skills 目录结构安装。
- 具体安装路径和格式以对应工具的官方文档为准。

## License

本仓库中的自创内容与外部收录内容分别遵循各自适用的许可证。外部内容的版权归原作者所有，具体许可请查看对应来源。

---

**Maintainer:** hwu8633-sketch
