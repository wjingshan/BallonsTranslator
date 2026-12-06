# 0017 合并上游 v1.5.25 / v1.5.26

- 日期：2026-12-06
- 状态：**已验证**
- 上游可提交性：—

## 上游这两个版本的变化

**v1.5.25**（2 提交，6 文件 / +108 −50）

- 纯文本粘贴不再继承选区里的「縦中横」（tate-chu-yoko）组：粘贴走
  `insert_plain_text`，只搬字符本身，不搬组标记

**v1.5.26**（10 提交，35 文件 / +1650 −468）

- 字体选择器重写：引入 `QAbstractListModel`，搜索走 `normalize_key` 归一化，
  大型字体列表滚动/输入明显变快，方向键与回车行为补齐
- 新增 qwen image 2.1 内绘模块（`modules/inpaint/inpaint_qwen_image.py`、
  `qwen_image_weights.py`）
- 修复叠加的全局描边：`with_primary_stroke` / `with_non_stroke_effects`
  合并为 `with_stroke_effects`，仅在未 override 时套用 `global_strokes`，
  字号缩放挪进描边判定内部
- 字体搜索取消只影响本地、保留已保存别名；离开字族选择器时保留高亮
- 混合字体文本：回车时把显示字族应用到全文；文本项名称按显示字族显示
- 测试侧稳定性：每个字号用例结束后释放画布 scene

规模：相对 v1.5.24 共 12 提交 / 35 文件 / +1650 −468。

## 冲突与解决

**零文本冲突**。本次本地改动与上游改动只重叠 4 个文件，全部自动合并：

| 文件 | 上游改的区域 | 本地改的区域 | 结果 |
| --- | --- | --- | --- |
| `ui/mainwindow.py` | `postprocess_translations` 的描边/效果应用 | 同函数头部的标点归一化、竖排/罗马字 override、`cap_font_size_outliers`、`apply_layout_overrides`、`not inpaint_only` 守卫 | 两侧都保留 |
| `text_engine/formatting/panel.py` | 字族/字重选择器整体重构（`entry_for_family` 改单参数） | `PAGE_WIDE_PARAMS`、`page_text_items`、`_apply_page_wide_option` | 两侧都保留 |
| `text_engine/item.py` | `keyPressEvent` 回车与可打印字符改走 `insert_plain_text_at_cursor` | 新增 `setRomanWordRotation`、新版 `setVerticalAlignment` | 两侧都保留 |
| `tests/test_run_pipeline_dialog.py` | 描边相关断言重写 | 无 | 随上游 |

静默丢失核查：4 个重叠文件的 `git diff --numstat` 与上游
`v1.5.24..v1.5.26` 逐文件完全相等（mainwindow 16/42、panel 235/130、
item 5/18、test_run_pipeline_dialog 26/56），本地代码没有被顶掉；
`git grep entry_for_family` 确认无残留的双参数调用。

## 顺带修掉的两个测试夹具缺陷

两处都**先在上游干净 v1.5.26 worktree 上复现**，属上游/历史遗留，不是本次合并引入：

1. `tests/test_run_pipeline_dialog.py`：`on_pagtrans_finished` 现在先算
   `translation_failed`，需要 `proj.get_page_progress()` 与 `idx2pagename()`；
   用例里的假 project 缺这两个方法，上游 v1.5.26 自身也报
   `AttributeError: 'types.SimpleNamespace' object has no attribute 'get_page_progress'`。
   给假 project 补两个 stub，模块 49 例全绿。
2. `tests/test_text_effect_panel.py`：v1.5.24 把画布入口从
   `bubble_control.cancel_drag()` 改成 `txtblkShapeControl.cancelDrag()`，
   而本仓测试假 `txtblkShapeControl` 只带了 `bubble_control`，
   导致 `panel.set_textblk_item` 全线报错（74 error，在 v1.5.24 合并后即存在）。
   给假对象补 `cancelDrag`，89 例只剩 1 例因缺 `data/testpacks` 夹具报错
   （上游仓库也不带该文件，属本机缺测试数据）。

## 本地自研功能核查（合并后仍在）

计数与合并前完全一致：`no_forced_wrap` 38、`push_no_forced_wrap` 6、
`_apply_no_forced_wrap_items` 2、`ffmt_change_vertical_alignment` 2、
`manual_font_size` 16、`font_size_outlier_ratio` 4、`setVerticalAlignment` 10、
`roman_word_rotation` 79、`bubble_layout` 68、`page_fit` 15、`layer_peek` 8、
`cap_font_size_outliers` 9、`apply_layout_overrides` 11、
`normalize_translation_punctuation` 7。

版本号随上游变为 `1.5.26`（`pyproject.toml:7`，`APP_VERSION` 只读这一处）。

## 验证

- 上游受影响模块：`test_font_family_resolution` 21 / `test_font_weight` 20 /
  `test_font_size_editing` 17 / `test_drawing_inpainter` 12 /
  `test_qwen_image_inpaint` 9 / `test_image_generation` 12 /
  `test_module_run_errors` 9 / `test_text_effect_domain` 33 /
  `test_canvas_inpaint_lifecycle` 21 / `test_run_pipeline_dialog` 49 —— 全绿
- 本地自研模块：`test_text_layout_page_wide_options` 8、`test_pipeline_layout_overrides` 5、
  `test_text_quick_actions` 22、`test_vertical_interaction` 15、`test_text_finishing_rules` 8、
  `test_text_roman_word_rotation` 16、`test_autofit_switch` 5、`test_font_size_cap` 4、
  `test_page_fit` 9、`test_layer_peek` 11、`test_text_style_shortcuts` 6、
  `test_text_vertical_anchor` 15 —— 全绿
- `test_vertical_alignment` 12 例 1 失败（`test_switching_alignment_translates_layout_and_preserves_hits`），
  与 v1.5.24 阶段一致，属本机字体度量既有失败
- `compileall` + 关键模块导入（`mainwindow`、`formatting.panel`、`utils.text_effects`、
  `utils.font_registry`、`text_engine.annotations`、`modules.inpaint.inpaint_qwen_image`）通过

## 已知遗留

- `tests/test_rich_text_annotations` 在本机进程级崩溃（`0xC0000005`），
  在干净 v1.5.26 worktree 上同样崩溃，非本次合并引入
- `tests/test_canvas_save_state` 本机仍触发 `0xC0000409`，合并前后一致
- `test_text_effect_panel` 剩 1 例依赖 `data/testpacks/textransform/imgtrans_textransform.json`，
  该夹具不在仓库内，需另取
- 字体选择器的新手感（搜索延迟、方向键、混合字体回车）只做了单测与静态验证，真机需目视验收