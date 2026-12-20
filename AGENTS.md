# AGENTS.md — AI 协作说明

本仓库是 8xflow 的 draw.io 图形库（`8xflow.xml`，diagrams.net 自定义图形库定义），用于绘制 8xflow 业务建模图。

## 仓库结构

- `8xflow.xml` — 图形库定义（单文件，核心产物）
- `README.md` — 使用说明
- `media/` — 截图等资源

## 修改约定

- 改动 `8xflow.xml` 时保持 XML 格式良好（well-formed），不要改动无关图形
- 提交信息用简短祈使句，例如 `feat: 新增 xxx 图形` / `fix: 修正 xxx 拼写`
- 不要直接向 `main` 推送；统一走分支 + Pull Request
- 本仓库是公开仓库：**不要提交任何公司内部信息、密钥或个人信息**

## 验证方式

```bash
python3 -c "import xml.etree.ElementTree as ET; ET.parse('8xflow.xml'); print('XML OK')"
```

## 常用协作方式

- Claude Code CLI：`git switch -c <branch>` → 修改 → commit → 推送分支 → `gh pr create`
- GitHub Copilot 桌面版：打开项目发起会话、Review PR
- 远程约定：上游 `zxj519/8xflow-drawio-lib` 只读参考；个人 fork `daltachange/8xflow-drawio-lib` 是推送 / PR 目标
