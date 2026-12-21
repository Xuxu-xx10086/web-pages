# web-pages

静态 HTML 网页作品合集，用于**多人协作维护**和**在线预览**，后续可整体打包上传到自己的服务器。

- 仓库地址：<https://github.com/Xuxu-xx10086/web-pages>
- 在线预览（开启 GitHub Pages 后）：<https://xuxu-xx10086.github.io/web-pages/>
- 首页导航：仓库根目录的 `index.html`

## 目录结构

```
web-pages/
├── index.html                     # 首页导航（卡片式入口）
├── mobile-bag/                    # 手机入袋 · 高校课堂微信小程序宣传页
│   └── index.html
├── mquant-apple/                  # M-quant · Apple 风格改版
│   └── index.html
├── ai-bigdata-center/             # AI 大数据研究中心
│   └── index.html
├── night-city-water/              # 水脉七科 · 夜之城下城区第七管网管护科
│   └── index.html
├── mquant-journey/                # M-quant · 从噪声到信号（含 assets/ 图片）
│   ├── index.html
│   └── assets/journey-20261216/
├── mquant-showcase/               # M-quant · 量化因子策略平台
│   └── index.html
├── .nojekyll                      # 告诉 GitHub Pages 不需要 Jekyll 处理
└── README.md
```

每个站点一个文件夹，入口统一叫 `index.html`，这样无论是 GitHub Pages 还是自己的 Nginx / 宝塔，都能直接用 `https://域名/文件夹名/` 访问。

## 多人协作约定

1. **不要直接在 `main` 分支改大文件。** 每位成员先拉一个自己的分支：
   ```bash
   git clone https://github.com/Xuxu-xx10086/web-pages.git
   cd web-pages
   git checkout -b feat/你的名字-改动说明
   ```
2. **只动自己负责的站点文件夹**，避免多人同时改同一个 `index.html` 产生冲突。新增站点时，新建一个英文小写短横线的文件夹，把入口命名为 `index.html`。
3. 改完提交并推送，然后在 GitHub 上发起 Pull Request，由仓库管理员审核后合并：
   ```bash
   git add .
   git commit -m "feat: 更新手机入袋宣传页文案"
   git push -u origin feat/你的名字-改动说明
   ```
4. 如果是 GitHub 网页直接上传文件：进入对应文件夹 → `Add file` → `Upload files`，同样建议先建分支再提 PR。
5. 不要在仓库里放：密钥、账号密码、未公开的客户资料、超过 50MB 的单个文件或视频源文件。

## 上传到自己的服务器

仓库内容就是纯静态文件，无需构建，两种方式任选：

- **方式 A：整站打包上传**。在仓库页 `Code → Download ZIP`，解压后把整个目录内容上传到服务器站点根目录（如 Nginx 的 `/var/www/html` 或宝塔的 `/www/wwwroot/你的站点`）。
- **方式 B：服务器拉取**（推荐，后续更新只需 `git pull`）：
  ```bash
  git clone https://github.com/Xuxu-xx10086/web-pages.git /www/wwwroot/web-pages
  # 以后更新
  cd /www/wwwroot/web-pages && git pull
  ```

## 本地预览

直接双击根目录 `index.html` 即可；或者用 Python 起一个本地服务（更接近线上效果）：

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```