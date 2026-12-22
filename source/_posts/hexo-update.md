---
title: Hexo 博文更新速查
date: 2026-12-22 16:20:00
categories: [技术, 博客搭建]
tags: [Hexo, GitHub]
---

**1. 进入博客目录（CMD）**

```cmd
cd /d D:\Projects\Blog
```

**2. 写文章**

新建用 `hexo new "文章标题"`。改旧文直接编辑 `source/_posts/` 下的对应文件，保存即可。

**3. 本地预览（可跳过）**

运行 `hexo s`，打开 [localhost:4000](http://localhost:4000/)，看完按 `Ctrl + C`。

**4. 发布**

先用 `git status` 确认所有改动都要公开，再执行：

```bash
git add .
git commit -m "更新博文"
git push
```

首页没变化？先看 [Actions 部署记录](https://github.com/xqw111111/xqw111111.github.io/actions)，成功后按 `Ctrl + F5` 刷新[博客首页](https://xqw111111.github.io/)。
