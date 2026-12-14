---
name: tool-software-design
description: Design, build, or review consistent engineering tool software UIs and workflows for measurement, metrology, image-analysis, data-processing, and lab/production tools. Use when Codex is asked to create, refactor, review, or standardize a desktop or web tool UI; define layout, parameter panels, recipe flows, operator/engineering modes, status/progress behavior, result presentation, or guardrails against workflow logic bugs.
---

# Tool Software Design

## 做之前必读 · 每次版本更新先确定交付方式

动手前先读本节，按本次用户要求确定交付方式。只改代码或文档时按需验证，不自动打包。用户需要安装包但没有明确授权正式发布时，默认走快速试用。

- **快速试用**（“给我试用版”“先发 EXE 测一下”“暂不发布”）。并行执行代码检查、受影响模块测试和 Windows 打包。交付前必须通过这些检查及打包后启动自检，验证本次改动的关键路径。全量回归在后台运行，交付时说明仍在运行或失败的项目。已知会导致闪退、数据损坏或计算错误的问题必须先修复。跳过常规覆盖升级和卸载验收。仅交付标明版本及构建号的试用包，不创建发布标签、不发布到 GitHub Releases、不更新 Latest 或正式下载链接。
- **正式发布**（用户明确要求正式发布或发布到 Releases）。必须通过代码检查、相关测试、全量回归、打包后启动自检、全新安装、覆盖升级、用户数据保留、卸载及安装包校验。只发布本轮验收通过的产物。任一必需项未通过就停止发布。

从启动构建到产物可用，试用目标为 5–10 分钟，正式发布目标为 15–25 分钟。目标用于衡量流程效率，不能据此跳过必需检查。遇到基础设施故障，优先重跑失败任务，源码变化后重新验证受影响的产物。

Use this skill to make tool software feel like one product family: visually consistent, easy to operate, clear about state, and resistant to stale results or invalid workflows. Favor the best patterns observed in the Surface/Rxy analyzer and Overlay Measure tools:

- Surface/Rxy strength: clear engineering analysis workspace, prominent result strip, multi-view visualization, modular implementation.
- Overlay Measure strength: production-ready workflow, right-side parameter inspector, role/mode guardrails, recipe management, progress/cancel feedback, detailed result tables.

## Default Layout

Start from this layout unless the existing product already has a stronger pattern:

```text
Top bar:     app title, version, current recipe/data, mode, global actions
Command bar: import/load, reset, zoom/view controls, analyze/calculate, export
Main area:   primary visual workspace on the left/center
Right side:  parameters, ROI, algorithm, recipe, export settings
Bottom bar:  status, progress, current stage, warnings, algorithm path/source trace
```

Use a narrow left rail only for step navigation or major modules. Do not put dense parameter configuration on the left for new tools. The primary data, image, plot, or canvas should be the first thing the user sees.

Avoid landing pages for tools. The first screen should be the actual working interface.

## Visual System

Use a quiet engineering style:

- Background: light neutral gray workspace; white panels/cards; subtle borders.
- Primary action color: stable blue. Use orange for warning/secondary measurement layers, green for pass/ready, red for error/destructive.
- Borders and radius: 1px neutral borders, 6-8px radius for controls and cards. Avoid nested cards.
- Typography: compact, readable, no hero-scale type inside tools. Use stable font sizes, not viewport-scaled fonts.
- Icons: use native or library icons for import, save, export, play/analyze, reset, zoom, table, settings, delete.
- Avoid decorative gradients, orbs, bokeh, marketing hero composition, and large empty ornamental areas.

Always set a CJK-capable UI font when Chinese labels are possible:

- Qt desktop: load or set `Microsoft YaHei UI`, fallback to `Microsoft YaHei`, `SimHei`, `Noto Sans SC`, then system default.
- Matplotlib: set `font.sans-serif` to `Microsoft YaHei`, `SimHei`, `Noto Sans SC`, `DejaVu Sans`; set `axes.unicode_minus = False`.
- Validate screenshots for missing glyph boxes before delivery.

## Workspace Patterns

Choose the main workspace based on the tool type:

- Image/vision tool: side-by-side image canvases, ROI overlays, scale bar, crosshair/axis indicator, zoom and display enhancement controls.
- Surface/metrology analysis: 2x2 or tabbed multi-view plot grid such as 3D, XY, XZ, YZ, with a top KPI strip.
- Data/log tool: table preview plus structured filters, parsed-result table, timeline or chart where useful.
- Batch tool: queue/list on the main surface, item status, batch summary, failure details, and export destination.

Keep the visual workspace stable. Hover states, labels, result updates, and loading messages must not resize the main layout.

## Right-Side Parameter Inspector

Put parameters on the right in grouped tabs or collapsible sections:

- Data/product info
- Input/import mapping
- ROI/region selection
- Algorithm parameters
- Quality thresholds
- Export/report settings
- Advanced settings

For every parameter:

- Show units next to the control or in the label.
- Set valid ranges, default values, and sensible step sizes.
- Use spin boxes/sliders for numeric values, combo boxes for finite options, checkboxes/toggles for boolean choices.
- Disable mouse-wheel changes on spin boxes and combo boxes in desktop tools unless the user is actively focused on that control.
- Hide or collapse advanced parameters by default.
- Put risky or recipe-changing parameters behind engineering mode when the tool may be used in production.

## Workflow State Machine

Define an explicit state model before wiring buttons. Typical states:

```text
empty -> input_loaded -> parameters_ready -> roi_ready -> running -> results_valid -> exported
```

Use the state model to drive UI enablement:

- Disable analyze/calculate until required inputs and parameters are valid.
- Disable export until results are valid.
- Disable import/reset/config changes while a calculation is running, except cancel.
- Invalidate stale results whenever input data, recipe, ROI, units, coordinate mapping, algorithm mode, or thresholds change.
- Show why a disabled action is unavailable through status text or tooltip.

Never let old results remain visually authoritative after the inputs that produced them have changed.

## Guidance and Feedback

Make the next useful action obvious without writing tutorial text into the app:

- Use button availability, current-step indicators, status bar messages, and inline validation to guide the workflow.
- Keep instructions short and contextual, such as "waiting for lower image", "ROI missing", or "recipe unverified".
- Use a bottom status bar for task status, current stage, progress percentage, cancel, and source/algorithm trace.
- Use modal dialogs only for destructive actions, irreversible recipe changes, authentication, or important blocking errors.

## Production And Engineering Modes

For tools used by operators or production lines, implement modes:

- Production mode: load approved recipes, import data/images, run measurement, export results. Lock algorithm parameters, local/shared recipe paths, and recipe import/publish.
- Engineering mode: allow parameter editing, ROI tuning, recipe import/save, path changes, and advanced diagnostics.
- Require explicit authentication or confirmation to enter engineering mode when the tool affects production measurements.
- Label unverified recipes and draft outputs clearly.

If the tool is engineering-only, still separate basic controls from advanced/risky controls.

## Recipe, Data, And Traceability

Treat recipes and exports as reproducibility artifacts:

- Include schema version, app version, units, coordinate mapping, algorithm mode, quality thresholds, ROI definitions, and source hashes where feasible.
- On recipe load, clear or invalidate stale detections/results that no longer match the recipe.
- On recipe switch, preserve imported data/images only when that behavior is deliberate and visible.
- Show current recipe/data name in the top bar.
- Provide an algorithm path or analysis summary for measurement results.
- Export enough metadata to reproduce the calculation.

## Results Presentation

Use layered result presentation:

- KPI strip for the few values users need immediately.
- Visual overlay/plot for spatial understanding.
- Detail table for review, sorting, copying, and export.
- Quality/status column for pass/fail, confidence, residual, or warning details.
- Repeatability/batch summary when repeated measurements are supported.

Use color consistently: blue for primary metric, orange for paired/lower-layer metric or warning, green for pass/ready, red for fail/error.

## Long-Running Operations

Run slow operations in a worker thread or background task. Keep the UI responsive.

Required behavior:

- Show progress, current stage, and cancel where practical.
- Prevent duplicate concurrent runs.
- Handle cancel and failure without corrupting current state.
- Leave prior valid results visible only if clearly marked as previous/stale; otherwise clear them.
- Write exports atomically when possible.

## Code Architecture

Separate UI shell, reusable widgets, state/workflow logic, domain services, and file/export logic.

Prefer this structure for larger Python/Qt tools:

```text
app.py or main_window.py
widgets/
panels/
dialogs/
services/
models.py
recipe/
export/
tests/
```

Avoid a single giant UI file. If a UI file grows past roughly 1500-2000 lines, split canvases, side panels, dialogs, and worker logic into modules unless the existing codebase strongly argues otherwise.

Keep computation testable outside the UI. UI code should call services, not contain core measurement algorithms.

## Required QA Before Delivery

Before finalizing a new or substantially changed tool UI, verify:

- A screenshot with representative demo data or sample images, not only an empty window.
- Chinese text renders correctly when Chinese labels may appear.
- No overlapping text, clipped buttons, or unreadable table columns at common desktop sizes.
- Primary workspace is not blank and remains correctly framed after resize.
- Right-side parameter panel scrolls cleanly and does not steal the primary workspace.
- Disabled/enabled states match the workflow state machine.
- Changing inputs, ROI, recipe, units, algorithm, or thresholds invalidates old results.
- Long calculations keep the UI responsive and expose progress/cancel.
- Export is disabled until valid results exist.
- Production mode locks risky controls, if production mode exists.
- At least one smoke test creates the main window and verifies major controls, tabs, default mode, and result/progress widgets.

When reviewing an existing tool, report findings in this order:

1. Blocking workflow logic bugs or stale-result risks.
2. Operator mistakes the UI currently allows.
3. Layout/readability issues visible in screenshots.
4. Missing status/progress/traceability.
5. Maintainability risks in UI architecture.

## Implementation Rule

When using this skill to build or modify a tool, do not stop at a static mockup if the user asked for a working tool. Implement the usable workflow, run it with demo/sample data when available, capture screenshots, and summarize the remaining risks.
