# GitHub Pages 部署指南

## 步骤一：创建 GitHub 仓库

1. 访问 https://github.com 并登录您的账号
2. 点击右上角的 "+" 按钮，选择 "New repository"
3. 仓库名称：`kppt`（或您喜欢的名称）
4. 选择 "Public" 或 "Private"
5. **不要**勾选 "Initialize this repository with a README"
6. 点击 "Create repository"

## 步骤二：上传代码到 GitHub

在项目目录下执行以下命令（在 PowerShell 或 CMD 中）：

```powershell
# 添加所有文件
git add .

# 提交更改
git commit -m "Initial commit"

# 添加远程仓库（将 YOUR_USERNAME 替换为您的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/kppt.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

## 步骤三：启用 GitHub Pages

1. 进入您的 GitHub 仓库
2. 点击 "Settings" 标签
3. 在左侧菜单中找到 "Pages"
4. 在 "Build and deployment" 部分：
   - Source: 选择 "Deploy from a branch"
   - Branch: 选择 `main` 分支，文件夹选择 `/ (root)`
5. 点击 "Save"

## 步骤四：访问您的网站

等待 1-2 分钟后，您的网站将可以通过以下链接访问：

```
https://YOUR_USERNAME.github.io/kppt/
```

（将 YOUR_USERNAME 替换为您的 GitHub 用户名）

## 更新网站

以后如果您修改了代码，只需要执行：

```powershell
git add .
git commit -m "更新描述"
git push
```

GitHub Pages 会自动重新部署！
