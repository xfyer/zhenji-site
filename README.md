# 易种草官网落地页（landing）

纯静态、零构建的单页落地页，用于提交微信开放平台作为「应用官网」过审。
托管在 GitHub Pages，直接 serve，无需 npm / 打包 / 构建步骤。

## 目录结构

```
landing/
├── index.html          # 单页落地页
├── assets/
│   ├── styles.css      # 全部样式（品牌红 #FF4B5C）
│   └── logo.png        # 品牌 logo
├── .nojekyll           # 空文件，禁用 GitHub Pages 的 Jekyll 处理
└── README.md           # 本文件
```

所有资源均用**相对路径**引用，兼容 GitHub Pages 子路径（`user.github.io/repo/`）部署。

## 本地预览

直接用浏览器打开 `index.html` 即可（无任何外部依赖）。或起一个本地静态服务：

```bash
cd landing
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 部署到 GitHub Pages

### 方式 A：landing/ 内容作为新仓库根目录（推荐，最简单）

1. 新建一个 GitHub 仓库，例如 `zhenji-landing`。
2. 把本目录 `landing/` 下的**全部文件**（`index.html`、`assets/`、`.nojekyll`）放到仓库**根目录**，提交并推送到 `main` 分支：

   ```bash
   cd landing
   git init
   git add .
   git commit -m "feat: 易种草官网落地页"
   git branch -M main
   git remote add origin https://github.com/<你的账号>/zhenji-landing.git
   git push -u origin main
   ```

3. 仓库页面 → **Settings → Pages** → Source 选 **Deploy from a branch** → Branch 选 `main` / 目录 `/ (root)` → Save。
4. 等 1~2 分钟，页面顶部会显示访问 URL：

   ```
   https://<你的账号>.github.io/zhenji-landing/
   ```

### 方式 B：用 gh-pages 分支（不想改主仓库根目录时）

如果落地页要放进已有仓库（比如本 monorepo），可把 `landing/` 内容推到独立的 `gh-pages` 分支：

```bash
# 在仓库根目录
git subtree push --prefix landing origin gh-pages
# 或手动：切到 gh-pages 孤儿分支，仅放 landing 内容
```

然后 **Settings → Pages** → Branch 选 `gh-pages` / `/ (root)` → Save。
访问 URL 形如 `https://<你的账号>.github.io/<仓库名>/`。

> 提示：`.nojekyll` 必须随内容一起部署，否则 GitHub Pages 默认的 Jekyll 可能跳过/改写 `assets/` 资源。

## 拿到 URL 填进微信开放平台

1. 部署成功后，**Settings → Pages** 顶部显示的 `https://....github.io/.../` 即为官网 URL。
2. 在浏览器（建议用手机微信内置浏览器）打开该 URL，确认能正常显示、logo 与文案无误。
3. 登录微信开放平台 → 对应移动应用 → 资料/官网字段，填入该 URL 提交审核。

## 上线前需替换的占位项

- **App 截图**：`index.html` 的「App 截图区」当前是 CSS 手机框 + 「截图待补」占位，按文件内注释替换为 `assets/shot-*.png` 真实截图。
- **APK 下载链接**：下载区 `href="#download"` 为占位，替换为真实 APK 下载直链。
- **联系方式**：页脚邮箱 / 电话为「待补」占位。
- **ICP 备案号**：页脚「备案号：待补」替换为真实备案号（并链接 beian.miit.gov.cn）。
