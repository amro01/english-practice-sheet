# GitHub Pages 部署指南

本指南说明如何将英文练习纸生成器部署到 GitHub Pages。

## 部署步骤

### 1. 启用 GitHub Pages

1. 进入你的 GitHub 仓库
2. 点击 "Settings" 选项卡
3. 在左侧菜单中找到 "Pages"
4. 在 "Source" 部分选择 "Deploy from a branch"
5. 在 "Branch" 下拉菜单中选择 "main"
6. 在文件夹选项中选择 "/docs"
7. 点击 "Save"

### 2. 等待部署

GitHub 会自动构建和部署你的网站。通常需要几分钟时间。

部署完成后，你可以在 Pages 设置页面看到网站地址，格式为：
`https://你的用户名.github.io/仓库名/`

### 3. 访问网站

部署成功后，用户可以通过以下地址访问：

- 主页（网页版）：`https://你的用户名.github.io/仓库名/Words_web.html`
- LaTeX版：`https://你的用户名.github.io/仓库名/Words_latex.html`

## 自动化部署（可选）

如果你想实现自动化部署，可以创建 GitHub Actions 工作流。在 `.github/workflows/deploy.yml` 中添加以下内容：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16'
    
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./docs
```

## 自定义域名（可选）

如果你想使用自定义域名：

1. 在仓库根目录创建 `CNAME` 文件，内容为你的域名
2. 在域名提供商处配置 DNS 记录
3. 在 GitHub Pages 设置中添加自定义域名

## 故障排除

### 网页无法访问

1. 检查 GitHub Pages 是否已正确启用
2. 确认文件是否在 `docs` 文件夹中
3. 检查文件名是否正确（区分大小写）

### 404 错误

1. 确认文件路径正确
2. 检查文件名拼写
3. 等待几分钟让 GitHub 完成部署

### 样式问题

1. 检查 HTML 文件中的 CSS 是否正确
2. 确认没有使用本地文件引用
3. 检查浏览器控制台是否有错误信息

## 更新网站

当你需要更新网站时：

1. 修改 `docs` 文件夹中的文件
2. 提交更改到 main 分支
3. GitHub 会自动重新部署

## 性能优化建议

1. 压缩图片文件
2. 使用最小化的 CSS 和 JavaScript
3. 启用 Gzip 压缩（GitHub Pages 自动处理）