# MapleLandscape

「枫糖空集·景观」是云枫 Mapher 的个人博客，围绕空集、几何与黑洞意象构建。站点不依赖前端框架，核心页面由静态 HTML、CSS、JavaScript 组成。

## 项目结构

```text
├── index.html          # 首页
├── essays.html         # 随笔列表
├── gallery.html        # 影像列表
├── about.html          # 关于
├── css/style.css       # 全局样式、动效与主题
├── js/main.js          # 交互、光标、预览与磁吸效果
├── js/blackhole.js     # 首页黑洞动效
├── fonts/              # JetBrains Maple Mono 字体
├── essays/             # 生成的随笔页与目录说明
├── images/             # 影像原图、缩略图与目录说明
├── friends.txt         # 友链数据
└── .github/workflows/  # 推送后部署
```

## 本地预览

任意静态服务器指向项目根目录即可，例如：

```bash
npx serve .
```

## 内容目录

- `essays/README.md` 说明散篇、文集与 front matter。
- `images/README.md` 说明普通影像、影像集、缩略图与封面。
- `friends.txt` 每行一条友链，支持 `链接 | 名称 | 简介 | 图标`。

页面内容遵循 CC BY-NC-SA 4.0；代码结构可供学习参考。
