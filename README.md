# 冬夜星信 · 3D 粒子圣诞树

一个单文件的 3D 粒子圣诞树网页（HTML/CSS/JS，无构建步骤）：书信开场、粒子圣诞树、可展开的合照球与方盒，支持手势感应（MediaPipe Hands，摄像头）和鼠标/键盘操作。

## 在线预览

https://bf-pig.github.io/christmas-tree-3d/

## 本地使用

直接双击 `index.html` 用浏览器打开即可（鼠标点击小球/方盒、空格平铺/合拢、←/→ 切换、H 隐藏界面）。

摄像头手势交互需要安全上下文（`https://` 或 `http://localhost`），例如：

```bash
python -m http.server 8088
# 然后打开 http://localhost:8088/
```

## 说明

- 手势识别依赖的 MediaPipe Hands 从 jsDelivr/unpkg 等 CDN 按需加载，离线时仅手势功能不可用。
- 页面内可以添加合照并导出「分享版」单文件 HTML，照片只保存在本地浏览器，不会上传到服务器。
- 文件来源：`christmas_tree_3d.html` 单文件版，本仓库以 `index.html` 命名以便 GitHub Pages 直接访问。
