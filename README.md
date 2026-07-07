# YUQI · 个人知识管理

让万物穿过。

## 部署到 GitHub Pages

### 1. 创建 GitHub 仓库
- 访问 [github.com/new](https://github.com/new)
- 仓库名：`yuqi-notes`（或其他你喜欢的名字）
- 选择 **Public**（Public 才能免费使用 GitHub Pages）
- 点击 **Create repository**

### 2. 上传文件
将本文件夹内的所有文件上传到仓库的 **main** 分支根目录。

方式 A：网页上传
- 进入新创建的仓库
- 点击 **"uploading an existing file"**
- 拖拽 `index.html` 到上传区域
- 点击 **Commit changes**

方式 B：命令行推送
```bash
cd yuqi-notes-deploy
git init
git add index.html
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/你的用户名/yuqi-notes.git
git push -u origin main
```

### 3. 开启 GitHub Pages
- 进入仓库 → 点击 **Settings** 标签
- 左侧菜单选择 **Pages**
- **Branch** 选择 `main` / `(root)`
- 点击 **Save**
- 等待 1-2 分钟，刷新页面，即可看到部署链接：
  `https://你的用户名.github.io/yuqi-notes`

### 4. 完成
打开上面的链接即可使用。

---

**注意**：数据保存在浏览器本地，更换浏览器或清除缓存会丢失。建议定期导出 `localStorage` 中的 `quicknote_data` 备份。
