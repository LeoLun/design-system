# design-system

Hermes 插件共享的 UI 设计规范、主题示例和点阵图表库，以项目级 Agent Skill 分发。

## 安装与更新

在要使用设计系统的项目根目录运行。默认安装到当前项目，使用 `-a codex` 可直接选中 Codex。

```sh
npx skills add LeoLun/design-system --skill hermes-design -a codex
npx skills check
npx skills update hermes-design -p
```

将项目生成的 `skills-lock.json` 提交到版本库。其他开发者可运行 `npx skills install` 恢复项目所用的版本。更新 Skill 后，由各项目单独检查和适配其界面。

## 设计资源

- [设计规范](skills/hermes-design/references/DESIGN.md)覆盖配色、排版、间距和组件。
- [深色示例](skills/hermes-design/assets/vercel-dark.html)和[浅色示例](skills/hermes-design/assets/vercel-light.html)可在浏览器中预览。
- [点阵图库](skills/hermes-design/assets/dot-matrix-charts-v3.html)可直接离线打开，包含主题切换、点阵参数和悬停交互。

在本仓库更新规范或示例，并检查深浅主题后提交。项目可按自己的节奏更新 Skill。

规范及预览的原始来源见[第三方声明](skills/hermes-design/references/THIRD-PARTY-NOTICES.md)。安装工具见 [Skills CLI](https://github.com/vercel-labs/skills)。
