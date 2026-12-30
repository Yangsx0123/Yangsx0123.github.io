# 个人网站使用说明

纯 HTML + CSS，不需要安装任何东西，也没有编译步骤。

| 文件 | 内容 |
|---|---|
| index.html | 首页 |
| research.html | 研究经历 |
| teaching.html | 讲义 |
| translations.html | 翻译的书 |
| cv.html / files/cv.pdf | 简历（网页版 / PDF） |
| style.css | 颜色和字体 |

## 在 GitHub 网页上传讲义
1. 打开仓库，进入 `files/handouts`，点 **Add file → Upload files**。文件名用英文，不要空格，例如 `kinematics.pdf`。
2. 打开 `teaching.html`，点铅笔图标编辑。
3. 在对应课程下复制 `<!-- -->` 里的那一行 `<li>...</li>`，贴到注释外面，改编号、标题、文件名。
4. 删掉 `Handouts coming soon.` 那一行，点 **Commit changes**。一两分钟后网站更新。

翻译的书同理：文件放 `files/translations`，编辑 `translations.html`。

## 更新简历
用新文件覆盖 `files/cv.pdf`（公开前去掉手机号），并同步修改 `cv.html`。

## 发布设置
仓库 **Settings → Pages → Deploy from a branch → main / (root)**。
