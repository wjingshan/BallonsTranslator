# 0019 合并上游 v1.5.28

- 日期：2026-12-23
- 上游 tag：`v1.5.28`（`116e188f`）
- 合并提交父节点：本地 `custom`（`60179732`，含 v1.5.27）+ `v1.5.28`
- 区间：`v1.5.27..v1.5.28`，13 提交，58 文件，+8547 −1981
- 版本号：`pyproject.toml` 随上游为 `1.5.28`

## 上游改了什么

| 提交 | 内容 |
| --- | --- |
| `f4964acf` | 自动对话字号在宽松/共享气泡内做平衡：`bubble_layout.py`（+102/−20）新增按气泡与整页中位数比较后统一缩放；`TextBlock._source_font_size`（源图墨迹尺寸，仅作比较证据，不参与流水线字号覆盖）与校验 |
| `42ca92c3` | 字体选择器把旧式系统家族（同一家族多字重登记成独立 family）合并为一个「伪分组」，仍保留各自字面；`font_registry.py` 大改（+239/−126），`setFontFamily` 现在接受 `str | FontEntry` |
| `a41e4f45` | Koharu 检测新增可选 `extra mask dilation`（`Mask dilation`，0–上限整数），`base.dilate_mask()` 共用；旧配置里非零但未启用的值会被忽略 |
| `d1b2668d` | 保存图片的排队在 worker 退出时不再丢：`io_thread` 接上 `finished → _start_pending_saves`，`waitFinished` 先 join 再排空队列，无 GUI 时也能 drain |
| `74f3e20e` | 整块矩形内绘保留周围上下文：矩形工具也带 `qwen_padding` 邻域（四边独立裁剪，角落选区也有 RGB 上下文），alpha 邻域按各工具原采样范围保留；预览改为必要时快照 |
| `ab36f6f0` | 页面级 LLM OCR 接受整数 `order` ID，统一归一化成字符串再做完整性校验 |
| `055e30d5` | 发布检查改用验证过的下载证书，启动失败写入日志 |
| `a0c3ac22` / `7d7cbefc` 等 | 巴西葡语、韩语随 v1.5.27 补齐；zh_CN / zh_TW 跟随新字符串（+13/−3）；README 与 9 种语言 README 更新 |

## 冲突（3 个，全部手工解决）

| 文件 | 冲突性质 | 解决方式 |
| --- | --- | --- |
| `ui/text_engine/formatting/commands.py` | import 区：本地多了 `contextmanager` + `QPointF`，上游多了 `Optional` | 三者都保留（`QPointF` 仍在 347 行本地代码里用，`Optional` 上游用） |
| `ui/text_engine/formatting/panel.py` | 本地在 `on_param_changed` 里插入 `PAGE_WIDE_PARAMS` 早返回块，上游把 `font_family` 加成 `font_size` 分支的 `elif` | 保留上游 `elif` 链（写入 `func_kwargs['weight_group']`），其后再接本地 `if param_name in self.PAGE_WIDE_PARAMS` 块。`PAGE_WIDE_PARAMS` 只有 `vertical_alignment` / `roman_word_rotation`，与 `font_family` 不交叉，两块互不干扰 |
| `resources/translate/zh_CN.qm` | 二进制 | 用合并后的 `zh_CN.ts` 重编：`pyside6-lrelease` → Generated 1242 translation(s)（1242 finished） |

## 本地适配核查（无新增代码需求）

- `bubble_layout.py` 自动合并后本地两处适配仍在：`BubbleFlow.__init__` 用 `layout.flow_alignment(True)`、`_maximum_size` 用 `layout.flow_alignment(vertical)`；`TextFit.__init__` 里 `if block.manual_font_size: auto_size = False` 仍在（上游新版只在构造处包了一层 `self.item = item`）。
- 上游新增的对话字号平衡走 `TextFit`，手动字号仍被守卫短路，不会被自动平衡改写。
- `setFontFamily` 签名放宽为 `str | FontEntry`，本地调用点都传字符串，`qfont_with_family` 对字符串分支行为不变。
- `configpanel.py` 只有上游 2 行小改，自动合并后本地气泡边距滑杆、自动放大开关、字号上限、peek 快捷键/按钮尺寸/描边全部在位。
- 本地自研锚点计数与 v1.5.27 合并后完全一致：`no_forced_wrap` 38、`push_no_forced_wrap` 6、`_apply_no_forced_wrap_items` 2、`ffmt_change_vertical_alignment` 2、`manual_font_size` 16、`font_size_outlier_ratio` 4、`roman_word_rotation` 79、`page_fit` 15、`layer_peek` 8、`cap_font_size_outliers` 9、`apply_layout_overrides` 11、`normalize_translation_punctuation` 7、`vertical_font_autofit_enabled` 8、`peek_original_shortcut` 4、`effective_vertical_alignment` 7、`flow_alignment` 4。

## 验证

`compileall` 通过（仅 `panel_finder.py` 无关 SyntaxWarning）；`mainwindow` / `bubble_layout` / `layout` / `vertical_layout` / `horizontal_layout` / `utils.config` / `configpanel` / `formatting.panel` / `formatting.commands` / `font_registry` / `textblock` 导入通过。

全绿（逐模块 `-m unittest`）：
`test_font_family_resolution`（2 skip）、`test_font_weight`、`test_font_size_editing`、`test_koharu_detector`、`test_drawing_inpainter`、`test_llm_ocr`、`test_module_run_errors`、`test_update_dialog`、`test_updater`、`test_codex_runtime`、`test_editing_layer_opacity`、`test_canvas_inpaint_lifecycle`、`test_canvas_cursor_lifecycle`、`test_text_effect_domain`、`test_brush_lines`、`test_magic_wand_canvas`、`test_bubble_editing`、`test_qwen_image_inpaint`（7 skip）、`test_image_generation`，以及本地自研模块 `test_text_layout_page_wide_options`、`test_pipeline_layout_overrides`、`test_text_quick_actions`、`test_vertical_interaction`、`test_text_finishing_rules`、`test_text_roman_word_rotation`、`test_autofit_switch`、`test_font_size_cap`、`test_page_fit`、`test_layer_peek`、`test_text_style_shortcuts`、`test_text_vertical_anchor`。

`test_font_registry` 是上游新增的 pytest 风格模块（本机无 pytest），用临时脚本补齐 `tmp_path` / `monkeypatch` 夹具后 29/29 通过。

基线既有失败（在干净 `v1.5.28` worktree 上逐个复现，与本次合并无关）：
- `test_bubble_layout` 11 例（v1.5.27 时 10 例；上游新增的 `test_growth_requires_clearance_and_a_stable_center` 与另 10 例在干净 v1.5.28 上同样失败），另 10 skip
- `test_horizontal_whitespace` 4 例、`test_drawpanel_config` 3 例、`test_run_pipeline_dialog` 2 例、`test_vertical_alignment` 1 例
- `test_canvas_save_state` 本机 `0xC0000409` 崩溃（干净 v1.5.28 同样崩）

## 遗留

- 本机无 pytest，`test_font_registry` 需要用临时夹具脚本跑；脚本不随仓库提交。
- `ballontrans_pylibs_win` 继续保留 `PySide6-Essentials`（只为重编 `.qm`，`qtpy` 仍选 PyQt6）。
- `test_bubble_layout` 的 11 例基线失败与 `test_canvas_save_state` 崩溃都是本机字体/环境相关，未在上游分支上处理。
