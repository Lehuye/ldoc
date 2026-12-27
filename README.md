# ldoc — Lehuye 操作文档站

Lehuye 最终用户操作文档，使用 [Hugo](https://gohugo.io/) 构建，**本仓只放内容**；
主题与样式来自共享主题仓 [`Lehuye/themes`](https://github.com/Lehuye/themes) 的 `doc` 主题。

## 目录结构

```
ldoc/
├── hugo.toml          # 站点配置（品牌、首页文案、菜单、appURL 等都在这里）
├── content/           # 全部文档内容（Markdown）
│   ├── _index.md      # 首页 front matter
│   └── docs/          # 文档章节（每个章节一个 page bundle：docs/<slug>/index.md）
├── themes -> /Volumes/About/themes   # 本地软链，指向共享主题仓根，不提交
└── .gitignore         # 忽略 public/、resources/ 与 themes 软链
```

`themes/doc` 主题通过 `themes -> /Volumes/About/themes` 解析（与参考站 `jdoc` 同款）：
Hugo 按 `theme = "doc"` 找到 `themes/doc`，而 `doc/static/css` 又是指向
`../../css`（即 `themes/css`）的相对软链，样式实体统一维护在 `themes/css`。

## 本地预览

Hugo 不在默认 PATH 时先加入 Homebrew 路径：

```bash
export PATH=/opt/homebrew/bin:$PATH
cd /Volumes/About/ldoc
hugo server --port 1314 --bind 0.0.0.0
# 打开 http://localhost:1314/
```

仅构建静态文件（产物在 `public/`，已被 git 忽略）：

```bash
hugo --minify --destination /tmp/ldoc-build
```

## 主题软链准备（换机器 / 重新 clone 后）

`themes` 是**绝对路径软链**，不能提交（他人 clone 后路径失效），已在 `.gitignore` 忽略。
本地需先把共享主题仓拉到固定位置，再建软链：

```bash
git clone git@github.com:Lehuye/themes.git /Volumes/About/themes
ln -sfn /Volumes/About/themes /Volumes/About/ldoc/themes
```

> 也可改用 Hugo Module / git submodule 管理主题，后续再评估。

## 新增一个文档章节

在 `content/docs/<slug>/index.md` 新建页面，front matter：

```yaml
---
title: "章节标题"
chapter: "01"          # 章节序号，显示为卡片角标
weight: 10              # 排序，越小越靠前（导航与首页卡片自动按 weight 生成）
description: "一句话摘要，显示在卡片与搜索摘要"
date: 2026-12-27
draft: false
---
```

无需改模板：首页章节卡片与左侧导航由 `themes/doc` 自动遍历 `Section=docs` 生成。

## 内容范围（当前口径）

- 仅面向**最终用户操作**，不写开发、打包、后端部署与数据库。
- 首批只写**注册会员（普通会员）与黄金会员**可使用的功能；管理员后台（`/admin/*`）、
  服务调度（`/scheduler`）等不在本手册范围。
- 会员权益数值以后端 `handle` 的权益表与账号实际下发、后台配置为准，文档中避免写死易变价格。
