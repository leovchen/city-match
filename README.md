# 城市性格匹配测试 · GitHub Pages 发布包

这个文件夹就是「可发布的网站根目录」。里面只有 `index.html` 一个文件，
它就是完整的网站（2.4 MB，单文件，不依赖任何外部资源）。

---

## 一、公开地址会是什么样

| 仓库名 | 网址 |
|---|---|
| `city-match` | `https://你的用户名.github.io/city-match/` |
| `你的用户名.github.io` | `https://你的用户名.github.io/` （根域名，更短） |

推荐用第一种：建普通仓库 `city-match`，网址带 `/city-match/`，
这样你以后还可以在同一账号下发别的项目，互不冲突。

---

## 二、最快方式：在网页上上传（不用装任何东西）

适合不想碰命令行的人，全程鼠标操作。

1. 打开 https://github.com/new
2. **Repository name** 填 `city-match`
3. 选 **Public**（必须是公开仓库，私有仓库的 Pages 需要付费）
4. **不要**勾选 "Add a README file"（保持空仓库，避免后面冲突）
5. 点 **Create repository**
6. 在新页面点 **uploading an existing file**（或直接访问
   `https://github.com/你的用户名/city-match/upload/main`）
7. 把本文件夹里的 `index.html` **拖进去**
8. 下方 **Commit changes** 点绿色按钮
9. 进入仓库 **Settings** → 左侧 **Pages**
10. **Source** 选 `Deploy from a branch`
11. **Branch** 选 `main`，目录保持 `/ (root)`，点 **Save**
12. 等 1–3 分钟，刷新页面，顶部会出现
    `Your site is live at https://你的用户名.github.io/city-match/`

> 首次部署通常 1–3 分钟。如果显示 404，先等 5 分钟再刷新，
> GitHub 的首次构建偶尔会慢一些。

---

## 三、命令行方式（可重复更新，推荐长期使用）

### 前置条件
- 已安装 Git（`git --version` 有输出即可）
- 已在 GitHub 建好空仓库 `city-match`

### 执行（在本文件夹 `publish-github` 里打开终端）

```bash
# 1. 初始化并提交
git init
git add index.html
git commit -m "发布：城市性格匹配测试"

# 2. 关联你的仓库（把 用户名 换成你自己的）
git branch -M main
git remote add origin https://github.com/用户名/city-match.git

# 3. 推送
git push -u origin main
```

推送时会要求登录：
- **密码位置要填 Personal Access Token，不是账号密码**
- 生成地址：https://github.com/settings/tokens
  → Generate new token (classic) → 勾选 `repo` → 生成后复制
- 用户名填 GitHub 用户名，密码粘贴这串 token

推送成功后，按上面第二节第 9–12 步开启 Pages（只需设置一次）。
以后再更新内容，只要：

```bash
git add index.html
git commit -m "更新内容"
git push
```

Pages 会自动重新部署，网址不变。

---

## 四、常见问题

**Q：访问出现 404？**
A：三种可能——① 刚创建，等 3–5 分钟；② Pages 没在 Settings 里开启；
③ 仓库是 Private。逐一核对。

**Q：页面打开是空白？**
A：确认文件名严格是 `index.html`（全小写，不能是 `Index.html` 或
`index.html.html`）。Windows 默认隐藏扩展名，改名时容易多出 `.html`。

**Q：图片、样式都没了？**
A：不会发生。这是单文件 HTML，32 张城市照片已用 base64 内嵌，
不依赖任何外部链接，断网也能完整显示。

**Q：想用自己的域名？**
A：Settings → Pages → Custom domain 填域名，然后在域名商处
添加一条 CNAME 记录指向 `你的用户名.github.io`。

**Q：更新后还是旧内容？**
A：浏览器缓存。强制刷新（Windows: `Ctrl+F5`，Mac: `Cmd+Shift+R`），
或用无痕窗口验证。

**Q：2.4 MB 会不会太慢？**
A：不会。GitHub Pages 走全球 CDN，且这是单文件、无额外请求，
首次加载通常 1–2 秒。

---

## 五、内容清单

- 45 道题、12 个生活维度、32 座中国城市
- 32 张城市实景照片（base64 内嵌）
- 结果页 9 大模块：契合榜 / 雷达图 / 推荐理由 / 城市画像 /
  五行 / 食住行游攻略 / 深度探索 / 折叠百科 / 分享卡
- 分享卡可一键保存为 PNG
- 响应式适配 320px – 1920px
