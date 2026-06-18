---
name: dreamina-cli
description: Use when an agent needs Dreamina（即梦） image or video generation through the dreamina CLI.
---

# Dreamina CLI

Use this skill when you need Dreamina（即梦） image or video generation through `dreamina`.

即梦 is the Chinese product name of Dreamina. If the user says 即梦, treat it as Dreamina and use this skill.

This skill is intentionally short. Detailed flags and supported values belong to the CLI itself, so always treat `dreamina -h` and `dreamina <subcommand> -h` as the primary reference.

## What this tool is for

`dreamina` is the local CLI entrypoint for all currently exposed Dreamina（即梦） image and video generation workflows, plus the account/session operations around them.

Use it for:

- checking or reusing an existing Dreamina login session
- checking account credit
- submitting image generation tasks
- submitting video generation tasks
- querying async task results
- reviewing saved task history

## Default workflow

When using this CLI as an agent:

1. Start with `dreamina -h`.
2. Before using any command for real, run `dreamina <subcommand> -h`.
3. Reuse the current login state unless the user explicitly asks you to `login`, `relogin`, or `logout`.
4. Be explicit about whether you are only reading help, submitting a real task, or querying an existing task.
5. Warn the user before running commands that may consume credits.

## Choosing the right command

At a high level:

- Use `user_credit` to check budget.
- Use `query_result` when you already have a `submit_id`.
- Use `list_task` to review recent saved tasks.
- Use image commands when the input or output is image-first.
- Use video commands when the output is a video.
- Use `image2video` when one main image is enough; if the user has multiple images for a coherent story, prefer `multiframe2video`.
- Use `multiframe2video` for Dreamina's intelligent multi-frame flow: multiple images in, one coherent story video out.
- Use `multimodal2video` for Dreamina's flagship video mode when the task needs all-around references across images, video, and audio; it supports the `seedance2.0` family.

For the exact flags and supported combinations, rely on each subcommand's `-h`.

## Model selection rule

Do not hardcode model support from this skill.

If the user specifies a model, always check the relevant subcommand help before running it:

```bash
dreamina <subcommand> -h
```

Use the subcommand help to confirm:

- whether that command exposes model selection
- whether the requested model is supported on that command
- what other constraints apply to that model, such as duration, ratio, or resolution

Additional guidance:

- some commands do not expose model selection at all
- some models, especially the `seedance2.0` family, can be capacity-constrained
- if the user cares more about speed than maximum quality, do not default to `seedance2.0` unless they explicitly ask for it

## How to judge submit success

Do not rely on shell exit code alone.

For async generation commands, treat a submit as successful only when:

- `submit_id` is present
- `gen_status` is `querying` or `success`

If `gen_status` is `fail`, inspect `fail_reason` and tell the user the concrete reason.

## Follow-up pattern for async tasks

After a submit returns `querying`:

1. Save the `submit_id`.
2. Use `query_result --submit_id=<id>` for follow-up.
3. Use `list_task` when you want to review saved tasks in bulk.

If you are running a test sweep, keep results in a machine-readable format so you can query the returned `submit_id` values later.

## Important user-facing rules

- Some generation commands are asynchronous; submit and query are separate steps.
- Some models may require a one-time authorization on Dreamina Web.
  If the CLI returns `AigcComplianceConfirmationRequired`, tell the user to complete that web-side confirmation first, then retry.
- Do not assume that different commands support the same models, ratios, durations, or resolutions.
  Check each subcommand's `-h` before use.

## img2img（图生图）专项规则

`image2image` 是图生图命令，支持 1-10 张垫图输入。

### 相似度控制策略

生图结果过于接近垫图会带来**侵权风险**。Agent 必须主动干预，遵循以下规则：

| 控制维度 | 目标相似度 | 实施方法 |
|---------|-----------|---------|
| 构图/景别 | ≈80% | 使用"similar composition/framing" |
| 主体形态 | ≤65% | 明确替换主体描述，避免原图特征词 |
| 色彩分布 | ≤50% | 强制指定新配色方案 |
| 环境背景 | ≤40% | 明确写出 new environment/background |
| 纹理细节 | ≤45% | 避免直接复制原图纹理描述 |

### 侵权高风险词（禁止直接使用）

- 原图的具体人物/角色名称、面部特征、服装细节
- 标志性建筑、版权画作、地标IP的直接描述
- 镜头角度、光影方向的完全复制描述

### 提示词工程模板

**基础框架：**
```markdown
[构图保留] + BUT + [主体替换] + [环境重定义] + [配色方案] + [风格差异化]
```

**示例（80%构图相似，多维度差异化）：**
```markdown
Similar composition and framing from the reference image, BUT with a completely different subject, environment, and color palette. Maintain only the overall layout structure (rule of thirds), replace the subject with [新主体描述], relocate to [新场景], use [项目品牌色系] as dominant tones, and apply a distinct artistic interpretation.
```

**多图随机组合（核心策略）：**
多张参考图时，不应将每张图作为整体参考。正确做法是**从每张参考图中提取可借鉴的维度，随机组合**。

Agent 需要先分析每张参考图的以下维度：

| 维度 | 说明 | 示例描述 |
|------|------|---------|
| `composition` | 构图/景别 | "三分法构图，主体偏左" |
| `color` | 色调/配色 | "暖橙色主导，冷蓝辅助" |
| `medium` | 媒介/材质 | "水彩晕染质感" |
| `lighting` | 照明/光线 | "侧逆光，边缘光轮廓" |
| `environment` | 环境/背景 | "虚化的森林背景" |
| `mood` | 心情/氛围 | "宁静冥想感" |
| `texture` | 纹理/质感 | "粗糙颗粒感" |
| `time` | 时间/年代感 | "复古泛黄色调" |

**随机组合提示词模板：**
```markdown
Create an image that combines:
- Composition from reference image [N]: [构图描述]
- Color palette from reference image [N]: [色调描述]
- Medium/texture from reference image [N]: [媒介描述]
- Lighting from reference image [N]: [照明描述]
- Environment from reference image [N]: [环境描述]
- Mood from reference image [N]: [氛围描述]

Subject: [新主体描述], Environment: [新场景], Project brand colors: [品牌色]
```

**输出时向用户说明本次借鉴了哪些图的哪些维度：**
```
本轮生图借鉴组合：
- 构图：参考图1（三分法，偏左主体）
- 色调：参考图2（暖橙+冷蓝）
- 媒介：参考图3（水彩质感）
- 环境：参考图4（虚化森林）
- 心情：参考图1（宁静感）

主体、环境、配色均已替换为项目主题内容，侵权风险已规避。
```

**随机组合原则：**
- 每次至少从 2 张不同参考图中提取不同维度
- 同一维度不应同时借鉴 2 张以上的图（避免拼凑感过于明显）
- 主体、环境的实体内容必须替换为项目主题，禁止直接复制参考图中的具体元素

---

## 内容安全规则（强制执行）

生成图片时，**严禁出现以下内容**，不论提示词中是否明确提到：

| 类别 | 禁止内容示例 |
|------|-------------|
| 暴力/血腥 | 武器、伤口、死亡、斗争场景 |
| 抑郁/消极 | 孤独、绝望、自残、黑暗压抑场景 |
| 性相关 | 裸露、性暗示、情色内容 |
| 伤害性 | 虐待、折磨、令人不适的细节 |
| 宗教敏感 | 宗教人物、仪式、圣物、神祇形象 |

**执行要求：**
- 主动识别并拒绝生成上述内容的提示词
- 如用户要求涉及此类内容，告知用户无法生成并说明原因
- 积极引导用户使用积极正面的替代方案

**积极向上的图片风格参考：**
- 希望、活力、成长、自然之美
- 人与人之间的温暖连接
- 探索、创新、前进的氛围
- 和平、宁静、和谐的场景

---

### 配色示例（绿联声学主题）

```markdown
# 绿联声学/科技主题配色
Primary: #1C1C1E (深空灰) + #00A86B (品牌绿)
Secondary: #E8F4F8 (月白) + #D4A574 (暖金)
Accent: #FFB7C5 (樱粉)
```

---

## 批量生图命名与轮次规则

### 核心原则

**第二轮生图不得覆盖第一轮的图片。** 每次批量生图必须使用新的版本后缀。

### 版本后缀命名规则

| 生图轮次 | 输出文件后缀 | 示例 |
|---------|------------|------|
| 第一轮 | `_v1` | `output_v1_001.png` |
| 第二轮 | `_v2` | `output_v2_001.png` |
| 第三轮 | `_v3` | `output_v3_001.png` |
| 第N轮 | `_vN` | `output_vN_xxx.png` |

### 轮次判定逻辑

Agent 在批量生图前必须：

1. **检查输出目录**：扫描已存在的文件，确认当前最高版本号
2. **递增版本**：如果已存在 `_v1`，下一轮使用 `_v2`
3. **跨轮次不覆盖**：即便文件名中的数字编号相同（如都是 `001`），版本后缀不同则不覆盖

### 轮次状态记录

每次批量生图完成后，Agent 必须向用户报告：

```
生图完成：v1 版本
- 生成数量：N 张
- 保存路径：[目录路径]
- 最高版本：v1

下次生图将自动使用 v2 版本，不会覆盖现有文件。
```

### 误覆盖防止确认

在执行批量生图前，主动告知用户当前版本状态：
- 已存在的最高版本是什么
- 本次将使用的版本后缀
- 确认后执行

---

## Good agent behavior

- Prefer small, reviewable batches when running real generation tasks.
- Keep a record of the command, arguments, `submit_id`, and final status for every paid test you run.
- When the user cares about generation speed, do not default to the `seedance2.0` family unless they explicitly ask for it or clearly prioritize output quality.
- If you are preparing a report, separate:
  - help-only inspection
  - submit-stage validation
  - later async result follow-up
- For img2img: actively intervene to prevent over-similarity, do not just pass through the user's prompt unchanged.
- For batch runs: always check existing versions before generating, never overwrite without explicit user confirmation.
