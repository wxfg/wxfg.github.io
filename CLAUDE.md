# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

个人技术笔记博客（标题"wxfg的笔记"），基于 Jekyll + [Chirpy 主题](https://github.com/cotes2020/jekyll-theme-chirpy)（gem `jekyll-theme-chirpy ~> 7.2`，由 chirpy-starter 生成）。主题的 `_layouts`、`_includes`、`_sass` 来自 gem，本仓库不包含；需要查看时用 `bundle info --path jekyll-theme-chirpy` 定位。主题文档：<https://github.com/cotes2020/jekyll-theme-chirpy/wiki>。

绝大部分改动是在 `_posts/` 中新增或修改中文 Markdown 文章（运维、Linux、Ceph、Java 等排障笔记）。

## 常用命令

```bash
bundle install                 # 安装依赖（CI 使用 Ruby 3.3）
bash tools/run.sh              # 本地预览（bundle exec jekyll s -l，带 livereload，默认 127.0.0.1:4000）
bash tools/run.sh -p           # 以 production 模式预览
bash tools/test.sh             # production 构建到 _site 并用 html-proofer 检查（不检查外链）
```

没有单元测试；`tools/test.sh` 是唯一的校验手段（检查内部链接、图片等）。

## 部署

推送到 `main` 后由 [.github/workflows/pages-deploy.yml](.github/workflows/pages-deploy.yml) 自动构建并发布到 GitHub Pages。CI 中 html-proofer 步骤已注释掉，所以构建能过不代表链接没问题，必要时本地跑 `tools/test.sh`。

`assets/lib` 是 git submodule（chirpy-static-assets），但 `_config.yml` 中 `assets.self_host.enabled` 为空（使用 CDN），CI 也未拉取 submodule。

## 文章约定

- 文件名：`_posts/YYYY-MM-DD-标题.md`，标题可含中文和空格。permalink 为 `/posts/:title/`。
- Front matter 格式（日期带 `+0800` 时区）：

  ```yaml
  ---
  title: 各种环境proxy设置
  date: 2025-01-13+0800
  categories: [运维,杂项]
  tags: [proxy]
  description:
  ---
  ```

  `description` 必须填写一句话摘要（概括问题/原因/解决方法或主要内容），不要留空；值中避免出现 `: `，以免 YAML 解析出错。
  `categories` 通常为两级 `[一级,二级]`。`layout`、`toc`、`comments` 由 `_config.yml` 的 `defaults` 提供，无需写。
- 图片放在 `assets/img/posts/<文章文件名去掉 .md>/`，以绝对路径引用：`![alt](/assets/img/posts/<目录>/xxx.jpg "title")`。
- **Liquid 转义**：代码块中出现 `{{ ... }}` 或 `{% ... %}`（如 Docker/Go 模板、nginx 变量）时，必须用 `{% raw %}` … `{% endraw %}` 包裹，否则 Jekyll 构建会失败或内容被吞掉。git 历史中多次因漏写/多写该标记而修复。
- 裸 URL 用尖括号包裹 `<https://...>`，确保 kramdown 渲染为链接。
- Chirpy 提示框语法：段落后加 `{: .prompt-tip }`（还有 `-info`、`-warning`、`-danger`）。
- 文章最后修改时间由 [_plugins/posts-lastmod-hook.rb](_plugins/posts-lastmod-hook.rb) 根据 git 提交历史自动生成，无需手写 `last_modified_at`。

## 其他

- 站点配置在 [_config.yml](_config.yml)（`lang: zh-CN`，`timezone: Asia/Shanghai`）；导航页在 `_tabs/`。
- 提交信息使用中文，描述具体改了哪篇文档及原因。
