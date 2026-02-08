# TechCorp 企业官网

基于 UI/UX Pro Max 技能打造的专业级扁平化设计企业官网模板。

## 🎨 设计风格

**Flat Design（扁平化设计）** - 基于专业UI设计系统生成
- ✅ 清晰简洁的视觉语言
- ✅ 专业商务蓝色主调（#2563EB）
- ✅ 高对比度橙色CTA按钮（#F97316）
- ✅ 无阴影、无渐变、简洁线条
- ✅ 专业SVG图标（无emoji）
- ✅ 优秀无障碍访问体验（WCAG AAA）

## 📐 设计规范

### 色彩系统
```
主色：#2563EB（蓝色）
辅助色：#3B82F6
CTA色：#F97316（橙色）
背景：#F8FAFC（浅灰）
文字：#1E293B（深灰）
```

### 字体系统
```
标题字体：Poppins（现代几何无衬线）
正文字体：Open Sans（清晰易读）
```

### 页面结构
```
Hero区 - 核心价值主张 + 数据统计
服务展示 - 6大核心服务卡片
行动号召 - 醒目CTA区
页脚 - 完整导航与联系方式
```

## 📁 项目结构

```
enterprise-website/
├── index.html          # 主页面（语义化HTML5）
├── css/
│   └── style.css       # 扁平化样式系统
├── js/
│   └── main.js         # 交互脚本
└── README.md           # 项目说明
```

## ✨ 特性亮点

### 视觉设计
- 专业SVG图标（Heroicons风格）
- 响应式网格布局
- 清晰的信息层级
- 高对比度配色方案

### 交互体验
- 平滑滚动导航
- 卡片悬停效果
- 按钮涟漪反馈
- 滚动触发动画
- 尊重用户动画偏好（prefers-reduced-motion）

### 无障碍访问
- 色彩对比度 4.5:1+
- 键盘导航支持
- 语义化HTML结构
- ARIA标签

## 🚀 本地预览

```bash
# 进入项目目录
cd enterprise-website

# 启动本地服务器（Python 3）
python3 -m http.server 8888

# 在浏览器中打开
open http://localhost:8888
```

## 📦 GitHub Pages 部署

1. 在GitHub创建新仓库（例如：techcorp-website）
2. 推送代码：
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/techcorp-website.git
git push -u origin main
```
3. 启用GitHub Pages：
   - Settings → Pages
   - Deploy from a branch → main branch /(root)
   - 等待部署完成

## 📱 响应式断点

- 桌面端：1280px+（3列网格）
- 平板端：768px-1024px（2列网格）
- 移动端：<768px（单列布局）

## 🛠️ 技术栈

- HTML5（语义化标签）
- CSS3（CSS Variables、Grid、Flexbox）
- Vanilla JavaScript（ES6+）
- Google Fonts（Poppins + Open Sans）

## 🎯 浏览器支持

- Chrome 80+
- Firefox 75+
- Safari 14+
- Edge 80+

## 📝 自定义指南

1. **修改品牌信息**
   - 编辑 `index.html` 中的公司名称和文案
   - 替换 SVG Logo（可使用 Figma 生成）

2. **调整配色方案**
   - 修改 `css/style.css` 中的 CSS Variables
   - 建议保持高对比度以确保可读性

3. **添加页面内容**
   - 在 `features` 部分添加更多服务卡片
   - 在 `cta-section` 修改行动号召文案

4. **SEO优化**
   - 添加 meta description
   - 配置 Open Graph 标签
   - 添加结构化数据（JSON-LD）

## 🔄 后续版本

- 添加联系表单功能
- 集成多语言支持
- 添加博客/新闻模块
- 暗色模式支持

## 📄 许可证

MIT License - 可自由使用和修改

---

**设计理念：** 基于 UI/UX Pro Max 技能库，采用 Flat Design 最佳实践，打造专业、现代、可访问的企业级网站模板。