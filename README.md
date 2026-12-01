# 王新皓 · 个人能力与经历画像

一个可以直接打开、也可以发布到 GitHub Pages 的交互式个人网站。以深色空间中的能力宇宙连接「用户洞察 → 产品设计 → 智能编排 → 评测迭代 → 产品落地」，用具体项目说明能力来源。

[在线浏览](https://seajelly-foever.github.io/personal-profile/)

## 文件与使用

- `index.html`：完整页面，样式、Canvas 粒子球体、交互和原创 SVG 示意图均内嵌，无 CDN、第三方字体或构建依赖。
- `.nojekyll`：让 GitHub Pages 直接提供静态文件。
- `.gitignore`：忽略系统文件和临时构建目录。

双击 `index.html` 即可离线浏览。也可以在这个目录运行 `python3 -m http.server 8080`，然后访问 `http://localhost:8080`。

支持鼠标响应的三维投影粒子球体、能力与项目联动、项目档案切换、滚动高亮时间轴、手机布局、项目详解和键盘操作。项目列表可用方向键以及 Home / End 切换。

顶栏可开关动态效果，默认尊重系统的「减少动态效果」偏好；画布离开可视区域或页面进入后台时停止持续绘制。动效偏好仅保存在当前浏览器中。页脚的「打印画像」可调用浏览器打印，也可在打印窗口选择保存为 PDF；打印视图包含全部六个项目。

## 内容依据

过往经历来自本人提供并授权使用的 AI 产品简历；近期工作结合实际项目记录与当前模块文档整理。Pulse 的公开项目依据为 [公开仓库](https://github.com/Seajelly-foever/Pulse-agent)。能力映射是根据项目进行的个人叙事提炼，不是第三方能力评分。

页面采用公开展示口径：只呈现个人职责、方法与交付类型；未包含手机号、私人邮箱、原始简历、内部文档地址、内部系统地址、评测数据或业务指标。项目示意图为原创解释图，不是线上产品截图。实现状态和上线状态分别表述。

## 发布到 GitHub Pages

1. 在自己的 GitHub 账号下新建公开仓库，例如 `personal-profile`。
2. 上传本目录中的 `index.html` 和 `.nojekyll` 到仓库根目录。也可以同时上传 README。
3. 进入仓库 **Settings → Pages → Build and deployment**，将 Source 设为 **Deploy from a branch**，选择 **main / (root)** 并保存。
4. 等待部署完成，以 Pages 设置页实际显示的访问地址为准。

项目仓库的默认地址格式为 `https://<GitHub用户名>.github.io/<仓库名>/`。如果仓库叫 `<GitHub用户名>.github.io`，则是账号主页地址。文件直接上传到仓库根目录，不要再套一层 `personal-profile` 文件夹。

官方依据：[创建 GitHub Pages 站点](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)、[GitHub Pages 简介](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)。

## 后续更新

页面内容集中在 HTML 底部：

- `capabilities`：五项能力的说明与关联项目。
- `projects`：项目摘要、问题、工作、交付与材料依据。
- `art`：项目解释图。
- `capMeta` / `projectMeta`：能力与项目的视觉配色、标签。
- `initUniverse`：粒子球体、轨道与鼠标空间响应。
- 工作时间轴和教育经历：HTML 的 `experience` 部分。

新增或改写内容后，同步更新页面底部的内容日期。项目文字作为固定内容维护，不支持直接接收访客输入的 HTML。
