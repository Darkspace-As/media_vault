<div align="center">

# Image Vault

**个人图床与媒体资源仓库**

Personal Image Hosting & Media Archive

![Storage](https://img.shields.io/badge/Storage-GitHub-181717?style=flat-square&logo=github)
![Media](https://img.shields.io/badge/Media-Images%20%26%20Videos-64748B?style=flat-square)
![Branch](https://img.shields.io/badge/Branch-main-3478F6?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active%20Archive-64748B?style=flat-square)

[仓库介绍](#仓库介绍) · [资源目录](#资源目录) · [引用方式](#引用方式) · [使用说明](#使用说明)

</div>

---

## 仓库介绍

Image Vault 是一个基于 GitHub 的个人图床与静态媒体资源仓库，用于统一保存、整理和引用图片及其他媒体文件。

主要用途：

- 博客、笔记和 Markdown 文档的图片引用。
- GitHub 项目 README、说明文档及界面截图。
- 个人图片、动图及视频资源归档。
- 通过 Git 记录资源变更，维护长期可复用的媒体链接。

本仓库仅作为资源存储使用，不包含独立图床应用、上传服务或自建 CDN。

## 资源目录

```text
image_vault/
├── image/
│   ├── 图片及媒体文件
│   ├── 按标识及日期组织的历史目录
│   └── 杂/                  # 其他分类资源
└── README.md
```

当前仓库包含 JPG、JPEG、WebP、GIF 和 MP4 等格式。已有文件名及目录结构保持不变，以避免影响历史引用。

[浏览资源目录](image/)

## 引用方式

### 原始文件链接

在 GitHub 中找到目标文件，使用 Raw 或复制原始文件链接功能获取地址。当前仓库的链接格式为：

```text
https://raw.githubusercontent.com/Darkspace-As/image_vault/main/<文件路径>
```

请将占位符替换为真实路径，例如 `image/your-image.jpg`（仅为示例，不代表实际存在的文件）。包含空格或非 ASCII 字符的路径应进行正确的 URL 编码。

### Markdown

```markdown
![图片说明](https://raw.githubusercontent.com/Darkspace-As/image_vault/main/image/your-image.jpg)
```

### HTML

```html
<img src="https://raw.githubusercontent.com/Darkspace-As/image_vault/main/image/your-image.jpg" alt="图片说明" width="600">
```

以上仅展示引用格式。图片链接的访问与加载表现取决于 GitHub 服务、网络环境和使用平台。

## 使用说明

- 新增文件建议采用具有唯一性的文件名，避免覆盖已经引用的资源。
- 不随意移动、重命名或删除已被外部文档使用的文件。
- 上传前适当压缩图片，避免将大型媒体文件作为日常图床资源。
- 仓库已由 `imagebed` 更名为 `image_vault`。请将历史 Raw 链接及第三方图床上传配置中的仓库名称同步更新，不依赖自动重定向。
- GitHub 是代码托管平台，本仓库不提供商业图床或 CDN 的可用性承诺。

## 隐私与版权

本仓库为公开仓库，上传的文件及其历史版本可能被他人访问。请勿上传账号凭据、私人证件、敏感截图或不应公开的个人信息。

媒体文件的相关权利归各自权利人所有。公开存储不代表授权他人自由复制、传播或商用。

---

<div align="center">

**Image Vault**

Store · Organize · Reference

</div>
