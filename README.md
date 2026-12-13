# Cover Studio

**批量生成 Kindle / KDP 书封面。一个 HTML 文件，零依赖，零上传，不上网。**

一次输入一整列书名，一次导出几十张符合亚马逊规格的封面。这是 Canva 结构上做不到的事——它只能一本一本来做。

> A zero-dependency, browser-only book cover generator built for KDP self-publishers.
> Paste a list of titles, export dozens of print-ready covers in one click. No upload, no account, no AI image generation, no stock photos.

---

## 在线直接用

👉 **https://YOUR-NAME.github.io/cover-studio/**

（把上面这行换成你自己的 GitHub Pages 地址，见文末部署说明）

不用下载，不用注册。手机浏览器也能打开。

![十二套版式](screenshots/showcase.png)

---

## 为什么不是又一个 Canva

三件事，Canva 和亚马逊官方 Cover Creator 都做不到：

**一、批量。** 低内容书作者一次上架 20 本，每本都要不同封面。Canva 是单张编辑器，20 本就是 20 次重复劳动，每次都从空白画布开始。这里是"书名一行一本"，导出按钮按一下，全部出完，按书名自动命名文件。

**二、尺寸合规。** 亚马逊的规格不是 1:1 也不是 16:9，是带出血比例的特定像素。手工在 Canva 里对齐，印刷出来经常差几个像素。这里三个尺寸是写死的常量，选哪个都对。

**三、没有素材来源问题。** 这个工具不调用任何图库、不生成 AI 图片、不加载任何外部资源。所有图形是浏览器 Canvas 画的，所有文字是系统字体渲染的。**所以你永远不会因为封面被投诉侵权。** 这一点对 KDP 是硬需求，因为版权投诉是封店最高频的原因之一。

---

## 功能

| 项目 | 说明 |
|---|---|
| 版式 | **12 套**：极简、深色、渐变、色块、纸感、侧栏、框线、大字、网点、斜纹、竖排、编号 |
| 尺寸 | 电子书 1600×2560 / 平装 6×9 1800×2700 / 方形 2000×2000 |
| 主色 | **18 种**预设 + 任意自定义取色 |
| 字体 | **6 套**：衬线、无衬线、粗标题、细体、宋体、楷体 |
| 中文排版 | 自动断行、末行孤字重排、竖排从右往左分列 |
| 批量 | 书名一栏一行，点导出全部生成，按书名命名；编号版式自动取序号 |
| 输出 | PNG / JPG，最高 2000px 宽，300 DPI 可印刷 |
| 依赖 | 无。没有 npm，没有 CDN，没有网络请求 |
| 数据 | 不上传，不收集，不发统计。断网也能用 |

---

## 十二套版式

![全部版式](screenshots/showcase.png)

中文书名、英文书名都试过，长标题会自动缩字号和换行，不会溢出画布。中文末行只剩一个字时会自动重新均分。竖排版式遇到中英文混排会退回横排，不会排成一竖条怪东西。

---

## 本地使用

```bash
git clone https://github.com/YOUR-NAME/cover-studio.git
cd cover-studio
```

双击 `index.html`。就这样，不需要 `npm install`，不需要起服务器。

---

## 直接出图（脚本调用）

带参数打开，页面只渲染封面本身，不带界面。适合批量出样张或做宣传图：

```
index.html?only=1&t=书名&theme=minimal&color=%23b33a2b&sub=副标题&author=作者名&font=serif
```

| 参数 | 值 |
|---|---|
| `t` | 书名（必填，中文用 URL 编码） |
| `theme` | `minimal` / `noir` / `gradient` / `block` / `paper` / `side` / `frame` / `bold` / `dots` / `stripe` / `vertical` / `number` |
| `color` | 十六进制主色，`#` 写成 `%23` |
| `sub` | 副标题 |
| `author` | 作者名 |
| `font` | `serif` / `sans` / `display` / `light` / `song` / `kai` |
| `size` | `ebook` / `paperback` / `square` |
| `i` | 序号，从 0 开始，编号版式显示为 01、02… |

配合无头浏览器就能完全自动化：

```bash
chrome --headless --screenshot=cover.png --window-size=800,1280 \
  "file:///path/index.html?only=1&t=The%20Quiet%20Hour&theme=minimal&color=%23b33a2b"
```

---

## 路线图

见 [ROADMAP.md](ROADMAP.md)。想去掉的功能、想加的版式，在 Issues 里说，票数高的先做。

已经明确不做的事，写在路线图里了，避免浪费彼此时间。

---

## 反馈

- **要功能 / 有建议** → [新建 Issue](../../issues/new?template=feedback.yml)
- **出 bug** → 同一个入口，选 bug 类型
- **想自己改** → 直接 fork，PR 欢迎

这个仓库的存在意义就是拿真实反馈。你说什么我都看。

---

## 许可

MIT。随便用，商用也行，改完不用署名。

唯一的要求：封面是你自己的作品，别拿这个工具去冒充人做的设计——没有意义，反正也没人看得出来。

---

## 部署到 GitHub Pages（一次性，3 分钟）

1. 注册 GitHub，验证邮箱
2. 右上角 **+** → **New repository**，名字填 `cover-studio`，选 **Public**
3. 上传本目录所有文件（网页端直接拖拽也行，不用装 git）
4. **Settings** → 左侧 **Pages** → Source 选 **Deploy from a branch** → Branch 选 `main`、目录选 `/ (root)` → Save
5. 等 1 到 2 分钟，刷新，页面顶部会出现你的地址：`https://你的用户名.github.io/cover-studio/`

把这个地址填回 README 第一行，就完成了。

> 仓库必须 Public，Pages 才免费。私有仓库的 Pages 要付费。
