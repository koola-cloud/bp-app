# BP 钱包下载页面

一个简洁优雅的移动应用下载引导页面，支持自动检测设备并提供相应的下载链接。

## 功能特性

- 🔍 自动检测用户设备（iOS/Android/桌面）
- 📱 智能显示对应平台的下载按钮
- 🎨 现代化渐变设计，响应式布局
- 📲 桌面访问时显示二维码下载区域
- 🔗 提供多平台下载链接

## 在线访问

网站将自动部署到 GitHub Pages：
- URL: `https://koola-cloud.github.io/bp-app/`

## 本地预览

直接在浏览器中打开 `index.html` 文件即可预览。

## 配置说明

在 `index.html` 中修改以下配置：

```javascript
// 替换为您的实际下载链接
const IOS_DOWNLOAD_URL = 'https://apps.apple.com/app/your-app-id';
const ANDROID_DOWNLOAD_URL = 'https://play.google.com/store/apps/details?id=your.package.name';
```

## 自定义

- **Logo**: 修改 `.logo` 部分的内容或添加图片
- **二维码**: 替换 `.qr-placeholder` 为实际的二维码图片
- **颜色主题**: 调整 CSS 中的渐变色和主题色
- **文案**: 修改标题、副标题和页脚信息

## 部署

提交代码到 `main` 分支后，GitHub Actions 会自动部署到 GitHub Pages。

### 启用 GitHub Pages

1. 进入仓库的 Settings > Pages
2. Source 选择 "GitHub Actions"
3. 提交代码到 main 分支即可自动部署

## 技术栈

- 纯 HTML/CSS/JavaScript
- 无需构建工具
- 无外部依赖

## 许可证

MIT License

---

© 2025 BP Wallet. All rights reserved.
