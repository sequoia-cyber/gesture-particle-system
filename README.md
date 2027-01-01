# 手势交互 3D 粒子系统

基于 **Three.js + MediaPipe Hands** 的零构建静态网页。摄像头画面仅在浏览器本地处理，不上传、不录制。

## 功能

- 双手实时识别：开合程度控制粒子聚合、扩散和整体缩放。
- 5 个粒子模板：爱心、花朵、土星、抽象佛像、烟花。
- 主色 / 辅色调节、粒子数量（1000–5000）、扩散强度、Bloom 辉光调节。
- 支持导入自包含 GLB/GLTF 模型，对模型顶点采样生成粒子。
- 无摄像头时支持鼠标拖拽、滚轮缩放、触摸和手动扩散滑杆。
- 响应式控制台，适配桌面和移动端。

## 本地运行

摄像头 API 要求安全上下文，建议使用本地 HTTP 服务：

```bash
python3 -m http.server 8080
```

打开 <http://localhost:8080>，点击“开启摄像头”并授权。

## 部署到 GitHub Pages

本项目是纯静态站点，直接将 `main` 分支根目录作为 Pages 发布源即可：

1. 推送到 GitHub 仓库。
2. 仓库 **Settings → Pages → Source** 选择 `Deploy from a branch`。
3. Branch 选择 `main` / `/ (root)` 并保存。
4. 访问 `https://<username>.github.io/<repository>/`。

也可以使用 GitHub Actions 部署，无需构建步骤。

## 已知限制

- MediaPipe Hands 与 Three.js 从公共 CDN 加载，首次打开需要网络。
- 实际延迟受设备性能、摄像头分辨率、光线和浏览器实现影响；低端设备可能无法稳定达到 100ms。
- GLB 导入只采样顶点位置，不保留材质、骨骼动画或完整模型层级。
- 摄像头权限需要 HTTPS 或 `localhost`；普通 `file://` 直接打开可能无法调用摄像头。
- 页面未包含后端、账号体系、数据收集或服务端接口。
