# JianCSS v2

JianCSS 是一个轻量、模块化的 CSS 组件库，包含常用 UI 组件、布局工具、主题色/暗色模式，以及可用于后台页面的侧栏布局与交互脚本。

## 特性

- **模块化 CSS**：`jian.css` 通过 `@import` 聚合组件样式，可按需裁剪
- **主题系统**：浅色 / 深色 / 跟随系统，支持主题色切换
- **组件与布局**：按钮、表单、表格、弹窗、下拉菜单、标签页、提示反馈、后台布局等
- **轻量 JS 行为**：`Theme` / `Table` / `Dialog` / `PJAX` / `Sidebar` / `Toast` 等
- **组件展示页**：`index.html` 提供组件示例
- **CSS 裁剪工具**：`installer.html` 可选择模块并生成精简 import 版或打包单文件
- **后台测试站点**：`examples/` 提供基于 JianCSS 的后台页面示例（侧栏、PJAX、设置页）

## 快速开始

### 1. 完整引入

```html
<link rel="stylesheet" href="jian.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">
<script src="jian.js"></script>
```

> 图标库按需引入；JianCSS 本身不强制依赖 Bootstrap Icons，但示例页面使用了它。

### 2. 按需引入

```html
<!-- 基础样式（建议保留） -->
<link rel="stylesheet" href="base/variables.css">
<link rel="stylesheet" href="base/reset.css">

<!-- 按需引入组件 -->
<link rel="stylesheet" href="components/button.css">
<link rel="stylesheet" href="components/card.css">
<link rel="stylesheet" href="components/form.css">

<!-- 工具/布局（按需） -->
<link rel="stylesheet" href="utilities/color.css">
<link rel="stylesheet" href="layouts.css">
```

### 3. 使用 CSS 裁剪工具

在本地 HTTP 服务下打开 `installer.html`，勾选需要的模块：

- 复制 / 下载 import 版 `jian.custom.css`
- 下载打包后的单文件 `jian.bundle.css`（会读取所选 CSS 模块并合并）

## 主题

```js
// 切换浅色/深色
Jian.Theme.toggle();

// 设置模式：light | dark | auto
Jian.Theme.setMode('auto');

// 设置主题色
Jian.Theme.setColor('#3b82f6', '#ffffff');
```

## 常用组件

```html
<!-- 按钮 -->
<button class="btn">默认</button>
<button class="btn bg-theme">主题色</button>
<button class="btn bg-clear">透明</button>

<!-- 弹窗 -->
<dialog id="demo" class="dialog dialog-md">
  <div class="dialog-header">
    <h3 class="dialog-title m0">标题</h3>
    <button class="btn bg-clear btn-icon" data-dialog-action="close" aria-label="关闭">
      <i class="bi bi-x-lg"></i>
    </button>
  </div>
  <div class="dialog-body">内容</div>
  <div class="dialog-footer">
    <button class="btn" data-dialog-action="cancel">取消</button>
    <button class="btn bg-theme">确定</button>
  </div>
</dialog>
<script>
  document.getElementById('demo').showModal();
</script>
```

```js
// Table
new Jian.Table('#table', {
  columns: [
    { key: 'name', title: '名称' },
    { key: 'status', title: '状态' }
  ],
  data: [
    { name: '项目 A', status: '进行中' }
  ],
  pagination: { pageSize: 10 }
});

// Toast
Jian.Toast('操作成功', 'success');
```

## 目录结构

```text
JianCSS-v2/
├── base/                  # 变量、重置、动画
├── components/            # 组件样式（按组件拆分）
├── layouts/               # 布局工具（flex/grid/spacing/responsive 等）
├── utilities/             # 工具类（颜色等）
├── examples/              # 后台测试站点示例（PJAX + 侧栏 + 设置）
├── jian.css               # CSS 入口（@import 聚合）
├── jian.js                # JS 行为（Theme/Table/Dialog/Pjax/Sidebar/Toast...）
├── layouts.css            # 布局入口
├── index.html             # 组件展示页
├── installer.html         # CSS 裁剪工具
└── README.md
```

## 页面入口

- `index.html`：组件展示页
- `installer.html`：CSS 裁剪工具
- `examples/index.html`：后台测试站点

## 开发说明

- 修改 `jian.js` 后建议执行：`node --check jian.js`
- `jian.css` 保留 `@import` 聚合作为入口；如需生产单文件，可使用 `installer.html` 生成打包版
- 示例页面建议通过本地 HTTP 服务打开（避免 `file://` 下的模块/资源读取限制）

## License

见 `LICENSE`。
