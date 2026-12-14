# 类型 4：矩阵 加工 + 成片展示（含多时间线批量编辑）规范

适用于**无配音、无字幕**的「加工画面 → 加工后产品展示」两段式矩阵短视频，以及所有需要对现有加密多时间线草稿进行**批量加标题、复刻参考标题样式、追加视频、加 BGM、挂转场、抽无字封面**的工程任务。

---

## 一、加工 + 成片展示业务口径（2 段式无口播结构）

1. **视频结构（2026-12-09/12-10 用户两次纠正后定稿：成品在前）**：
   - `成品展示（≈3s，volume 0.001 静音） → 加工画面（≈8–10s，保留原声）`（可 `8+5` / `10.5+2.5` 微调）。12月3日批为旧结构「加工→成品」，**12/9 起一律成品在前**，勿再按旧顺序搭建。
   - 标准轨道构成：`2` 个视频段 + `1` 个两行标题 + `1` 条 BGM + `1` 个段间转场（要求精确段长时省略转场，见下）；**草稿内不放配音、不放字幕**。
2. **选片硬性禁忌**：
   - 同条视频的多段素材必须来自**同一组**（同一素材文件夹），禁止跨组混剪。
   - **禁止**「原料展示 / 毛坯 / 吊装毛坯」作为成品收尾镜头；**禁止**成品段无工件、无加工画面、件型不符或开头纯空镜。
   - **跨批次历史排重（必做）**：选片前扫描本机同客户全部历史草稿汇总**历史已用镜头清单**（`used_all` 口径），历史批次出现过的镜头一律排除；仅批内向量去重不够。
   - 批量选片与阶段区分优先委派 **`video-read`**（`scan` 分组入库 → `wall` 图墙或 `embed`/`cluster` 向量去重筛选 → `inspect`/`slice` 核对 `domain-checklist.md` 的毛坯/成品红线并沉淀 `material_cards.json` 复用）；若工作区 `docs/clients/` 配置了客户专属素材总表，使用前必须先用 `Test-Path` 探测可用性，且以 `video-read` 实际核验画面为准；可用区间不足时优先换片（仅收尾镜头允许约 `0.53` 慢放补足）。
3. **定进刀起点（不从 0 起）**：
   - 加工段 `source_timerange.start` 不从 0 起，必须根据**进刀动作**定起点；通过 `video-read` 的 `inspect --scene`（必要时 `--start/--end` 二次放大）与 `slice` 动态确认真进刀而非空转，并写入 `usable_segments`（单条轻量可备用 `find_cut_start.py` 辅助看曲线）。
   - 人员口径：正脸/背影侧影/多人归为 `face_or_body` 拦截排除；局部动作手（`action_hand_only`：扶件/装夹/戴手套/吹扫）可保留在加工段。
4. **矩阵包装规范**：
   - **画布**：统一 `1080×1920`（9:16 竖屏），配合下述几何模板撑满画幅。
   - **转场**：统一 `is_overlap=true` 挂正文前一段 `seg0`，时长常见 `466666µs` 或 `1466666µs`（如叠化 `6724845717472416269`、圆幕闪现 `7654108372534349097`、炫光 `6726707814028284423`，可各条轮换）；调用 `jy_ops.attach_transition()` 挂载，注意核对不要误落到片尾衔接处。**冲突口径**：`is_overlap` 会吃掉两侧各约 0.467s——用户要求精确段长（如「成品 3.000s + 加工 10.000s」）时**改硬切**（或给段补时长），装饰批才挂转场。
   - **标题**：两行黄字 `#ffde00`（solid `[1, 0.8706, 0]`）、黑描边 `border_width=0.08`、**无阴影**（`has_shadow=None`），`font_size=13`（长句 `≥26` 字降为 `12`），`styles[].range=[0, len(text)]`（`\n` 计入）。
     - **矩阵标题生成口径**：先读取工作区 `docs/clients/` 对应客户档案（如有）；通用默认遵守**无营销感、无数字与时间数据、限两句以内**，聚焦具体设备型号与加工工艺卖点（必要时可抛开画面细节仅写设备工艺）；先输出 `| 序号 | 产品 | 标题 |` 表格供用户确认，**未确认前不写入草稿**。
   - **BGM**：`type` **必须为 `"music"`**（严禁写 `"audio"` 或 `"local"`，否则时间线不画音轨块）；同批每条尽量选不同曲目；音量与淡入淡出按批次要求（矩阵纯信息流常用 `volume=0.65` 无淡变，或按要求加淡入淡出与静音裁剪；需要“热门无人声音乐”时先探测本机曲库或近期同客户草稿 `audios` 材质，避免重复）。
   - **片尾双流程**：① 草稿内用 `jy_ops.build_video_segment` 追加片尾段并更新 `duration`；② 导出成片后批量拼接片尾（含中文路径一律用 **Python 调 ffmpeg**，禁止写 `.ps1`）。
5. **1080×1920 几何与材质注册**：
   - 几何模板：横屏源 `scale 3.1605` 撑满高度、竖屏源 `1.0`、售后 544×960 源 `1.0074`。
   - **主轨加工/成品段构造一律用 `jy_ops.build_local_video_segment`**（完整 22 字段本地材质 + ffprobe 源真实时长 + 非 0 进刀起点 + volume/clip 模板，见引擎 SKILL.md §2.2），批量注册后调用 `jy_ops.sync_library_durations(p)` 同步素材库登记。精简材质（缺 `category_name:"local"`/`local_material_id`/`check_flag`、duration 记片段长）会导致右键「重选时段」灰显——12/9 批 30 条实证，修复脚本已收编为上述函数。

---

## 二、多时间线批量工程管线（调用 `jianying-editor-skill/scripts/jy_ops.py`）

1. **先探测分流**：
   ```powershell
   $env:PYTHONUTF8="1"
   py C:\Users\Admin\.agents\skills\jianying-editor-skill\scripts\jy_ops.py probe --draft "<草稿目录>"
   ```
   - `duration_us == 0` → **空时间线，跳过并在报告点名**（不要生成零长段）。
   - 已有 `text` 轨 → 就地调用 `jy_ops.set_text_material_text` 改文字，不要再加第二条文本轨。
   - 有内容但无 `text` 轨 → 调用 `jy_ops.clone_text_track_from_reference(ref_v, target_v, title_text)`。
   - 标题条数与有效时间线条数不一致时，按名称排序对齐有内容的时间线并先向用户复述映射关系。
2. **批量改写铁律**：
   - **不克隆末段**（末段常带静音/缩放/滤镜），统一用 `jy_ops.build_video_segment` / `build_audio_segment` / `build_text_segment` 构造干净段。
   - 跨轨克隆标题必须换新**四类 UUID**（material / aux / track / segment）并回填 `material_id` 与 `extra_material_refs`；时长取**目标时间线自身** `target_v["duration"]`。
   - 加 BGM 前用 `jy_ops.leading_silence_us()` 检测前导静音（`silence_start ≤ 0.05s` 时从配对 `silence_end` 起播）。
   - 追加视频到末尾后必须更新 `v["duration"]`。
3. **写盘与独立复核**：
   - 统一走 `jy_ops.write_with_snapshot(p, draft_root, writes)`（先全量 `validate_content` → 整草稿快照 `<draft>_bak_<ts>` → 逐条事务写回 + `verify_on_disk` SHA-256 复核；任一条失败即停并自动从快照回滚本次已提交的时间线，若回滚失败则报错返回快照路径与受影响时间线）。
   - 写完后重新 `decode` 核对新段时长、材质路径、`styles[].range` 与转场；**重要批量写盘后再跑 `jy_ops.stability_recheck(p, delay_s=20)`**——剪映运行中自动保存会延时覆盖写盘结果（12/10 三次实证：修复被覆盖、淡变被抹、30 条被挤掉 2 条），`stable=False` 立即告警并请用户彻底退出剪映后重写。
4. **抽无字封面**：
   ```powershell
   $env:PYTHONUTF8="1"
   py C:\Users\Admin\.agents\skills\jianying-editor-skill\scripts\jy_ops.py cover --draft "<草稿目录>" --out "<输出目录>"
   ```
   - 默认用 `estimate_main_end_us` 排除片尾短段、跳过 `path==""` 复合片段与带平台标签的顶层搬运片，按 `render_index` 优先底层素材轨，再用拉普拉斯方差挑帧。
   - 自动通过 `rotation_to_cv2` 应用草稿段 `clip.rotation`，并用 `safe_imwrite`（`cv2.imencode`）避开中文路径静默写入失败。
5. **已知缺口与注意事项**：
   - **批量结构翻转 / 删线 / 换源**及**封面帧时间线渲染**（每线定帧 → 3s 静帧 mp4 → 新建「封面帧」线，含旋转/缩放/平移/关键帧/复合片段递归）尚未产品化进 `jy_ops.py`；注意 `jy_ops cover` 仅抽单帧应用 `rotation`，不含缩放平移关键帧与复合片段，勿混用。
   - **克隆坑**：`clone_timeline` 重名返回 `{"ok": False, "error": …}`，必须检查返回值再取 `timeline_id`；构建循环中途崩溃会残留 nx 克隆垃圾，写前先清理索引与 `Timelines\` 目录中的克隆残留。
