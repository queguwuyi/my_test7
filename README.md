# 开源软件开发课程文档（MkDocs + GitHub Actions）

本项目是《开源软件开发》课程实验七的实践内容，使用 [MkDocs](https://www.mkdocs.org/) 结合 Material 主题编写技术文档，并通过 GitHub Actions 在代码推送到 `main` 分支后自动构建静态站点，部署到 `gh-pages` 分支，由 GitHub Pages 托管访问。

## 项目结构

```
my-docs/
├── docs/                  # Markdown 文档源文件
│   ├── index.md           # 首页
│   ├── about.md           # 关于本项目
│   ├── guide.md           # 使用指南
│   └── api.md            # API 参考
├── .github/
│   └── workflows/
│       └── deploy.yml     # GitHub Actions 自动部署工作流
├── mkdocs.yml             # MkDocs 站点配置（站点名、主题、导航）
└── README.md              # 项目说明
```

## 技术栈

- 静态站点生成：MkDocs
- 主题：Material for MkDocs
- 持续部署：GitHub Actions（`JamesIves/github-pages-deploy-action@v4`）
- 部署分支：`gh-pages`

## 个人信息

- 班级：2024级计算机科学与技术1班
- 姓名：胡湘江
- 学号：202403050127
- 课程：开源软件开发

## 在线访问地址

https://queguwuyi.github.io/my-docs/
