# 0018 合并上游 v1.5.27

- 日期：2026-12-14
- 状态：**已验证**
- 上游可提交性：—

## 上游 v1.5.27 的变化

一次大版本，17 提交 / 50 文件 / +5439 −2638：

- **气泡排版整体重写**：`BubbleFlow`（`bubble_layout.py`）接管分栏规划，
  新增 `bands()` / `ranked_plans()` / `flow_anchor()`；`layout.py` 的
  `flow_layout_passes()` 改成生成器逐轮喂图元方案；气泡内文字支持居中与
  左右/上下对齐；对话框字号按同组（`bubble_group`）与整页中位数做平衡
  （`limit_dialogue_sizes`）
- **字适应重做**：`fit_text_in_shape` 的过程式搜索抽成 `TextFit` 类，
  改按文档字号表 `DocumentFontSizes` 精确探测，并支持多块协同限制
- **自动排版气泡边距可调**：`pcfg.bubble_margin_ratio`（0–1，默认 0.75，
  下限 4px），设置面板新增滑杆
- **qwen image 内绘**：CUDA 块控制、上下文边距、共享权重复用、区域
  alpha 恢复、大图混合的峰值内存限制（新增 `qwen_placement.py`）
- **Koharu 检测**去重后再做掩码投影；Qt6 画布光标在首个鼠标事件前恢复的
  保护；中日繁/韩本地化与样式表更新

## 冲突与解决

7 个文件有文本冲突（含 2 个翻译文件）：

| 文件 | 冲突性质 | 解决 |
| --- | --- | --- |
| `utils/config.py` | `let_autolayout_flag` 后同时插入字段 | 上游 `bubble_margin_ratio` + 本地 `vertical_font_autofit_enabled`/`font_size_outlier_ratio`/`peek_*` 全保留 |
| `ui/configpanel.py` | 相邻槽位各插了控件与回调；`on_autolayout_changed` 签名变了 | 控件两套都留；回调采用上游 `toggled` 语义（`enabled: bool`）+ 上游 `on_bubble_margin_changed`；`sync_from_pcfg` 里两边的初始化都保留 |
| `text_engine/vertical_layout.py` | 同一处 `planned_break` 与本地整词不跨列逻辑 | 合并为上游的 `bool(line_not_set) and …` 守卫 + 本地 `wrap_bottom`/`word_end` 整词下沉 |
| `text_engine/horizontal_layout.py` | 同一处“落版后竖向对齐” | 上游气泡内按 flow slot 做水平锚定；非气泡分支保留本地 `vertical_anchor_shift`（顶/中/底），并把已删除的 `_translate_space_rows_y` 换成上游 `_translate_rows(0, dy)` |
| `text_engine/layout.py` | ① import 行 ② `flow_layout_passes` 主循环 | ① 合并成一份 import（去掉已无引用的 `VerticalAlignment`）② 整体采用上游生成器版本（本地在该函数里的两行枚举修正随代码一起迁到 `bubble_layout`） |
| `text_engine/bubble_layout.py` | `fit_text_in_shape` 被抽成 `TextFit` | 采用上游 `TextFit`，把本地 `manual_font_size` 守卫搬进 `TextFit.__init__`（手改字号不参与探测） |
| `resources/translate/zh_CN.ts` | 文件尾：本地追加 `PageFitButton` 上下文 vs 上游收尾 | 保留本地上下文 |

## 关键语义适配（不是文本冲突，但不改就崩）

上游新代码把 `fontformat.vertical_alignment` 直接当 `TextAlignment` 用：
`TextAlignment(layout.fontformat.vertical_alignment)`。本地的这个字段是
`VerticalAlignment`（`Auto = -1`），`TextAlignment(-1)` 会抛 `ValueError`。

处理：在 `SceneTextLayout` 增加 `flow_alignment(vertical)`，把
`effective_vertical_alignment()` 映射成 `Top→Left / Center→Center /
Bottom→Right / Auto→Left`（数值上与上游 `Top/Center/Bottom = 0/1/2` 一致），
`layout._flow_anchor`、`BubbleFlow.__init__`、`nested_envelope` 调用点全部改走它。

另外上游删掉了 `SceneTextLayout.set_flow_shape` 与
`HorizontalTextDocumentLayout._translate_space_rows_y`，本地引用已全部替换为
`item.layout.flow_profile = profile` 与 `_translate_rows`；`set_flow_shape`
已无残留调用。

## 本地自研功能核查（合并后仍在）

`no_forced_wrap` 38 / `push_no_forced_wrap` 6 / `_apply_no_forced_wrap_items` 2 /
`ffmt_change_vertical_alignment` 2 / `manual_font_size` 16 / `font_size_outlier_ratio` 4 /
`roman_word_rotation` 79 / `page_fit` 15 / `layer_peek` 8 / `cap_font_size_outliers` 9 /
`apply_layout_overrides` 11 / `normalize_translation_punctuation` 7 /
`vertical_font_autofit_enabled` 8 / `peek_original_shortcut` 4 —— 与合并前一致。
`bubble_layout` 68→84、`setVerticalAlignment` 10→14 是上游新增调用；
`effective_vertical_alignment` 8→7 是上游把本地那段内联对齐代码搬进
`BubbleFlow` 后改由 `flow_alignment` 统一调用。

## 翻译与 .qm

- `zh_CN.ts`：上游重新生成了整个文件（+1064 −989），本地 122 行新增条目
  （西文整词旋转、垂直对齐、探图快捷键/按钮、字号上限、页适配按钮）自动合并后仍在。
- `zh_CN.qm`：二进制无法合并，按 `doc/localization.md` 的官方流程重建：
  `pip install PySide6-Essentials` 后用 `ballontrans_pylibs_win\Scripts\pyside6-lrelease.exe`
  编译合并后的 `.ts`，产出 1240 条全部完成。`qtpy` 仍解析到 PyQt6，不影响运行后端。
  （PySide6-Essentials 保留在该环境里，方便下次上游改 `.ts` 时直接重编。）

## 验证

- 上游受影响模块：`test_bubble_editing` 31、`test_koharu_detector` 32、
  `test_brush_lines` 19、`test_magic_wand_canvas` 7、`test_canvas_cursor_lifecycle` 10、
  `test_text_effect_domain` 33、`test_drawing_inpainter` 13、`test_qwen_image_inpaint` 20(7 skip)、
  `test_canvas_inpaint_lifecycle` 24、`test_image_generation` 12、`test_module_run_errors` 9、
  `test_font_family_resolution` 21、`test_font_weight` 20、`test_font_size_editing` 17 —— 全绿
- 本地自研模块：`test_text_layout_page_wide_options` 8、`test_pipeline_layout_overrides` 5、
  `test_text_quick_actions` 22、`test_vertical_interaction` 15、`test_text_finishing_rules` 8、
  `test_text_roman_word_rotation` 16、`test_autofit_switch` 5、`test_font_size_cap` 4、
  `test_page_fit` 9、`test_layer_peek` 11、`test_text_style_shortcuts` 6、
  `test_text_vertical_anchor` 15 —— 全绿
- 有失败但与上游/基线一致（逐个在干净 worktree 上复现过，非本次引入）：
  `test_bubble_layout` 10 例（字体度量 + 上游自带）、`test_horizontal_whitespace` 4 例、
  `test_drawpanel_config` 3 例、`test_run_pipeline_dialog` 2 例（retired 选项迁移）、
  `test_vertical_alignment` 1 例（本地 `custom` 上也一样失败）
- `test_text_effect_panel` 89 例仅 1 例因缺 `data/testpacks` 夹具报错；
  `test_rich_text_annotations` 仍是本机 `0xC0000005` 崩溃（干净上游同样崩）
- `compileall` + 关键模块导入（mainwindow / bubble_layout / layout / vertical_layout /
  horizontal_layout / config / configpanel）通过

## 已知遗留

- 上游把气泡排版几乎重写，实际观感（居中对齐、对话框字号平衡、边距滑杆）
  需真机目视验收，本轮只做静态与单测验证
- `test_canvas_save_state` 本机仍触发 `0xC0000409`，合并前后一致
