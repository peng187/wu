# 6.3西湖项目代码

一个基于 Three.js 的「断桥残雪」浏览器 3D 漫游场景。

## 功能
- 断桥拱形桥面、石栏杆与积雪
- 西湖湖面、远山、宝石山保俶塔剪影、垂柳与岸边灯笼
- 第一人称视角：鼠标环视、WASD/方向键移动、Shift 奔跑、空格跳跃
- 实时雪花粒子、风力与降雪强度调节
- 清晨、白昼、黄昏、夜色的时间变化

## 运行
直接使用现代浏览器打开 `index.html`。由于使用 ES Modules 和 Three.js CDN，建议通过本地静态服务器运行，例如 VS Code 的 Live Server。

## 操作
- 点击「进入西湖」并允许鼠标锁定
- WASD / 方向键：移动
- 鼠标：环视
- Shift：奔跑
- Space：跳跃
- Esc：释放鼠标
- 右上角面板：调整降雪、风力与时间

## 部署到 GitHub Pages
在仓库 Settings → Pages 中，将部署来源设为 Deploy from a branch，选择 `main` 分支和 `/ (root)` 目录后保存。项目目前位于仓库子目录 `6.3西湖项目代码/`；若要以独立网址直接发布该目录，可将该目录作为 Pages 发布源，或后续配置 GitHub Actions 将此目录发布到 Pages。
