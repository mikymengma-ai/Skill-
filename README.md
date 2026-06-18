# 墨水屏批量生图工作流

> 基于 **Claude Agent + dreamina-cli skill** 的批量生图流水线。
> 让设计师只需提供参考图，AI 自动反推提示词、批量出图、版本管理。

---

## 项目结构

```
dreamina-batch-image-workflow/
├── template/                 # ① 工作流模板（每个新项目从这里 cp 出去）
│   ├── README.md
│   ├── 项目配置.yaml
│   ├── 项目需求模板.md
│   ├── 墨水屏批量生图工作流.md
│   ├── 风格参考/             # 放参考图（每个风格 3-5 张）
│   ├── 提示词工作台/         # 阶段 A 输出
│   ├── 生成图/               # 阶段 C 成品
│   └── 日志/                 # 阶段 C 状态落盘
└── skill/                    # ② Skill 文件（让 Agent 理解纪律）
    ├── cursor/               # Cursor 编辑器用
    │   ├── SKILL.md
    │   └── 墨水屏批量生图工作流.md
    └── claude-code/          # Claude Code CLI 用
        └── SKILL.md
```

---

## 快速开始

### 1. 复制模板到新项目

```bash
cp -R template/ ~/Desktop/我的项目-2026Q3/
```

### 2. 在 Cursor 中加载 skill

`Settings → Features → Rules → Add Rule → 指向 skill/cursor/`

或在 `~/.cursor/rules/` 下软链：

```bash
ln -sf "$(pwd)/skill/cursor" ~/.cursor/rules/dreamina-batch-image-gen
```

### 3. 填写项目需求

```bash
cd ~/Desktop/我的项目-2026Q3/
cp 项目需求模板.md 项目需求.md
# 编辑 项目需求.md，只改"变量段"4 处（项目名称/项目需求/图片生成说明/节日清单）
```

### 4. 把参考图放进对应目录

```bash
mkdir -p 风格参考/感恩节 风格参考/国庆节 ...
# 把每个风格 3-5 张参考图拖进对应目录
```

### 5. 启动 Agent

在 Cursor 中告诉 agent：

```
请在 ~/Desktop/我的项目-2026Q3/ 跑批量生图工作流
```

Agent 会自动按 `墨水屏批量生图工作流.md` 执行 **A（风格反推）→ B-0（预算闸门）→ C（4 subagent 并行）→ D（汇总）** 4 个阶段。

---

## 核心优势

| 优势 | 数据 |
|---|---|
| 单次出图量 | **40×**（1-2 张/小时 → 80+ 张/次） |
| 风格调试周期 | **10×**（1-2 天 → 1-2 小时） |
| 新项目启动配置 | **6-12×**（30-60 分钟 → 5 分钟） |
| 积分成本 | **↓ 4×**（按张计费，省 75%） |
| 单张微调 | **↓ 4× + 版本号自动管理** |
| 故障恢复 | **100%**（按 jsonl 续跑） |

---

## 文档导航

- [`template/README.md`](./template/README.md) — 模板使用说明（5 步启动）
- [`template/墨水屏批量生图工作流.md`](./template/墨水屏批量生图工作流.md) — 4 阶段流水线 SOP
- [`template/项目需求模板.md`](./template/项目需求模板.md) — 用户填写入口
- [`skill/cursor/SKILL.md`](./skill/cursor/SKILL.md) — Cursor 加载的 skill（41 条工程纪律）

---

## License

MIT