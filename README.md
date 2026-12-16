# my-docs

本项目使用 MkDocs 编写技术文档，并通过 GitHub Actions 自动构建、部署到 GitHub Pages。

- `docs/`：Markdown 文档源文件（首页、关于、指南、API）
- `mkdocs.yml`：站点名称、Material 主题与导航配置
- `.github/workflows/deploy.yml`：自动构建与部署工作流
- `gh-pages` 分支：保存构建生成的静态网站文件

推送到 `main` 分支且 `docs/` 或 `mkdocs.yml` 发生变化时，工作流会自动运行，将 `site` 目录发布到 `gh-pages` 分支。

网站地址：https://__GH_USER__.github.io/my-docs/
