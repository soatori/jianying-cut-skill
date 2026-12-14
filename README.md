# jianying-cut

剪映 Pro（Windows）通用短视频剪辑与包装 **Skill 总控入口**，面向 AI Agent 使用：覆盖 4 类实际生产流程，按需加载对应参考规范，所有草稿读写统一交由底层引擎 `jianying-editor-skill` 执行。

## 适用场景

触发关键词：剪映剪辑、粗剪、精剪、字幕对齐、重点句包装、花字音效、信息流混剪、矩阵批量加标题 / 转场 / BGM / 抽封面、展台 Q&A 访谈等。

开工前先根据需求和素材按片段选择相关参考文件。

| 类型 | 典型特征 | 参考规范 |
|---|---|---|
| 1. 对话访谈 | 多人出镜 Q&A / 展台访谈，需去 NG 与声画不符处理 | [references/type-1-interview.md](references/type-1-interview.md) |
| 2. 文案口播 | 单人口播录制，内容粗剪 + 口癖精剪两遍法 | [references/type-2-talking-head.md](references/type-2-talking-head.md) |
| 3. 信息流 AI 语音 + 素材混剪 | 文案 + 语音合成配音 + 字幕分句定镜 + 工业/产品素材混剪 | [references/type-3-ai-montage.md](references/type-3-ai-montage.md) |
| 4. 矩阵 加工 + 成片展示 | 无配音无字幕两段式矩阵片；多时间线批量加标题/BGM/转场/抽封面 | [references/type-4-matrix-batch.md](references/type-4-matrix-batch.md) |

按需扩展（不要无条件全读）：

- **重点句包装与音效**：仅类型 1、2 需要花字、同屏版式、动画音效时读取 [references/packaging-and-sfx.md](references/packaging-and-sfx.md)。
- **客户专版规范**：若任务涉及特定客户或账号，检查工作区 `docs/clients/` 下的客户档案（Skill 自身保持通用）。

## 目录结构

```
jianying-cut/
├── SKILL.md                          # 总控入口：类型分流 + 全局硬性铁律
└── references/
    ├── type-1-interview.md           # 对话访谈：结构编排、轻倍速、分段线性防漂移字幕映射
    ├── type-2-talking-head.md        # 文案口播：照本/发现式分流、两遍法粗剪精剪
    ├── type-3-ai-montage.md          # AI 语音混剪：配音对齐、每 2–3 句一镜、9:16 几何模板
    ├── type-4-matrix-batch.md        # 矩阵批量：成品3s在前+加工两段式、历史排重、多时间线批量工程管线
    └── packaging-and-sfx.md          # 重点句同屏版式（8 套结构族）、语义动画、音效防撞
```

## 全局硬性铁律（4 类共用）

1. **底层引擎唯一**：草稿解码、克隆、校验、转场、裁剪（`apply_keep_blocks`）、素材暂存与写盘一律通过 `jianying-editor-skill`（`jianying_project.py` / `jy_ops.py` / `media_stage.py`）执行；禁止另写独立加解密或直接写草稿文件。
2. **写盘守卫**：
   - 草稿根目录存在 `.locked`（草稿正被剪映打开）→ 一律阻断写入并询问用户；
   - 仅 `JianyingPro.exe` 进程运行（无 `.locked`）→ 不阻断，提示后继续；
   - 写盘先 clone 时间线或 dry-run，已授权的变更通过检查后直接写入，超出授权范围的覆盖或删除先询问，写后独立 `decode` 磁盘复核；
   - 写盘后提醒用户**重启剪映 Pro 或退出草稿重进**才能看到最新内容，重开前勿在旧会话保存。
3. **跨技能协作边界**：
   - 素材筛选、画面理解、定起止点与素材卡片 → `video-read`；
   - 字幕断句、字数控制与字号像素度量 → `subtitle-processing`；
   - 类型 3 配音 → 语音合成；
   - 路径一律 `Test-Path` 实测，严禁写死历史会话 ID、临时目录或未验证的本机路径。

## 依赖

本 Skill 只负责业务口径与流程编排，实际运行依赖以下同机 Skill / 环境：

- **`jianying-editor-skill`**（必需）：剪映加密草稿的读取、克隆、事务写回与审计脚本（`jy_ops.py`、`sfx_audit.py` 等）。
- **`video-read`**：素材扫描、图墙快扫、向量检索、逐镜核验与 `material_cards.json` 沉淀。
- **`subtitle-processing`**：竖屏字幕分段（单行 ≤13 字）、帧网格对齐与像素度量预览。
- **剪映 Pro（Windows）** 与 **Python 3**（含 ffmpeg 可用，中文路径场景一律用 Python 调 ffmpeg）。

> 参考文件中出现的本机绝对路径（如 `C:\Users\Admin\.agents\skills\...`）为编写环境示例，实际使用时须按当前机器 `Test-Path` 探测后替换。

## 使用方式

1. 将本目录放入 Agent 的 Skill 目录（如 `~/.agents/skills/jianying-cut`）。
2. 用户提出剪映剪辑类需求时，Agent 读取 `SKILL.md`，按素材识别类型，仅在歧义影响成片时询问。
3. 按类型加载对应 `references/*.md`，结合底层引擎执行剪辑、包装与批量工程任务。