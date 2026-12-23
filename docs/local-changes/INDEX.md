# 本地改动索引

| 序号 | 日期 | 标题 | 状态 | 上游可提交性 | 记录 |
| --- | --- | --- | --- | --- | --- |
| 0001 | 2026-10-20 | 安装 v1.5.20 基线并建立 git 记录 | 已验证 | — | [0001-install-baseline.md](0001-install-baseline.md) |
| 0002 | 2026-10-20 | 文字框内垂直对齐（顶/中/底） | 已验证 | 需改造 | [0002-frame-vertical-alignment.md](0002-frame-vertical-alignment.md) |
| 0003 | 2026-10-20 | 竖排西文整词旋转（紧凑） | 已验证 | 需改造 | [0003-roman-word-rotation.md](0003-roman-word-rotation.md) |
| 0004 | 2026-10-20 | 上游提 PR 用的干净改动包 | 已验证 | — | [0004-upstream-pr-bundle.md](0004-upstream-pr-bundle.md) |
| 0005 | 2026-10-20 | 修复：勾选整词旋转后竖排几何不更新 | 已验证 | 适合 | [0005-roman-rotation-cache-invalidation.md](0005-roman-rotation-cache-invalidation.md) |
| 0006 | 2026-10-20 | 面板未绑定时，两个排版选项作用于整页 | 已验证 | 需改造 | [0006-page-wide-layout-options.md](0006-page-wide-layout-options.md) |
| 0007 | 2026-10-20 | 批量「运行」时自动应用两个版面选项 | 已验证 | 需改造 | [0007-pipeline-layout-options.md](0007-pipeline-layout-options.md) |
| 0008 | 2026-10-20 | 收尾四条：控件本地化、整词不跨列、省略号、连续标点 | 已验证 | 需改造 | [0008-finishing-touches.md](0008-finishing-touches.md) |
| 0009 | 2026-10-20 | 竖排换行两条收尾规则（整词压缩/溢出、避免孤字） | 进行中 | 适合 | [0009-wrapping-refinements.md](0009-wrapping-refinements.md) |
| 0010 | 2026-10-20 | 上传前整理与勾选清单 | 待上传 | — | [0010-upload-checklist.md](0010-upload-checklist.md) |
| 0011 | 2026-11-09 | 改版独立成 custom 分支，master 回到上游基线 | 已验证 | — | [0011-branch-layout.md](0011-branch-layout.md) |
| 0012 | 2026-11-09 | 合并上游 v1.5.21 | 已验证 | — | [0012-merge-v1.5.21.md](0012-merge-v1.5.21.md) |
| 0013 | 2026-11-09 | 手动字号不被载入期自动放大覆盖 | 已验证 | 适合 | [0013-manual-font-size-mark.md](0013-manual-font-size-mark.md) |
| 0014 | 2026-11-18 | 合并上游 v1.5.22 并恢复 ↵ 自由换行 | 已验证 | — | [0014-merge-v1.5.22.md](0014-merge-v1.5.22.md) |
| 0015 | 2026-11-22 | 手工移植上游 v1.5.23 的三条修复 | 已验证 | 适合 | [0015-upstream-v1.5.23-fixes.md](0015-upstream-v1.5.23-fixes.md) |
| 0016 | 2026-11-26 | 合并上游 v1.5.24（气泡旋转手柄、O 图层透明度） | 已验证 | — | [0016-merge-v1.5.24.md](0016-merge-v1.5.24.md) |
| 0017 | 2026-12-06 | 合并上游 v1.5.25 / v1.5.26（字体选择器重写、qwen image 内绘、描边叠加修复） | 已验证 | — | [0017-merge-v1.5.25-26.md](0017-merge-v1.5.25-26.md) |
| 0018 | 2026-12-14 | 合并上游 v1.5.27（气泡排版重写、TextFit 字适应、边距可调、qwen 内绘增强） | 已验证 | — | [0018-merge-v1.5.27.md](0018-merge-v1.5.27.md) |
| 0019 | 2026-12-23 | 合并上游 v1.5.28（对话字号平衡、旧式系统字族分组、Koharu 掩码膨胀、保存排队不丢、矩形内绘上下文） | 已验证 | — | [0019-merge-v1.5.28.md](0019-merge-v1.5.28.md) |

说明：状态取值 `验证中` / `已验证` / `已回滚`；上游可提交性取值 `适合` / `需改造` / `不适合` / `—`。
