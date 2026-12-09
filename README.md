# christmas-tree-v17.6

一棵会转、会飘雪、会放烟花的圣诞树，单个 `index.html`，零依赖、零构建，直接丢到 GitHub Pages 就能跑。

## 效果

- 2600 颗光点沿螺旋线排布成圆锥，透视投影 + 实时旋转（拖动可手动转，松手有惯性）
- 红、金、青、粉、白五色小灯随机点缀并各自呼吸闪烁
- 顶端五角星脉动发光，底部一圈暖光与薄雪
- 全屏飘雪、星空闪烁，点击任意位置放烟花
- 「许个愿」按钮：从树顶炸出一簇金色粒子
- 「颂歌」按钮：WebAudio 现场合成《Jingle Bells》，不加载任何音频文件
- 滚轮缩放、响应式适配手机竖屏、支持 `prefers-reduced-motion`

## 本地预览

直接双击 `index.html`，或：

```powershell
Start-Process .\index.html
```

## 部署到 GitHub Pages

这里的文件名必须是 `index.html`（GitHub Pages 的默认入口），所以版本号写在页面标题和仓库名里。

方式一 · 网页上传（最省事）

1. GitHub 右上角 `+` → `New repository`，仓库名填 `christmas-tree-v17.6`，选 `Public`，点 `Create repository`
2. 进入仓库 → `Add file` → `Upload files`，把这个文件夹里的 `index.html` 拖进去 → `Commit changes`
3. `Settings` → 左侧 `Pages` → `Source` 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)` → `Save`
4. 等 1 分钟左右刷新，Pages 顶部会给出地址：`https://<你的用户名>.github.io/christmas-tree-v17.6/`

方式二 · 命令行

```bash
git init
git add index.html README.md
git commit -m "christmas-tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

推送后同样去 `Settings → Pages` 打开一次即可，之后的每次 push 会自动重新发布。

## 常见问题

- 打开是 404：Pages 首次构建需要 30–90 秒，稍等刷新；确认文件在仓库根目录且确实叫 `index.html`
- 样式或动画不对：用 `Ctrl + F5` 强刷，Pages 有 CDN 缓存
- 想要自定义域名：`Settings → Pages → Custom domain` 填自己的域名并按提示加 CNAME 解析

## 说明

页面内的文字、配色、光点数量都在 `index.html` 里集中修改：`TREE` 控制树形，`FOLIAGE` / `ORNAMENT` 控制颜色，`MELODY` 控制旋律。
