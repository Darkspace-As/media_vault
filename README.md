<div align="center">

# Media Vault

**个人图床与媒体资源仓库**

Personal Image Hosting & Media Archive

![Storage](https://img.shields.io/badge/Storage-GitHub-181717?style=flat-square&logo=github)
![Media](https://img.shields.io/badge/Media-Images%20%26%20Videos-64748B?style=flat-square)
![Branch](https://img.shields.io/badge/Branch-main-3478F6?style=flat-square)

[资源目录](#资源目录) · [上传规范](docs/GUIDELINES.md) · [资源索引](docs/INDEX.md) · [引用方式](#引用方式)

</div>

---

## 仓库介绍

Media Vault 是基于 GitHub 的个人图床与静态媒体资源仓库，用于保存、整理和引用图片、动图、视频以及笔记和项目配图。不是独立图床应用或商业 CDN。

## 资源目录

| 目录 | 存放内容 |
| --- | --- |
| [notes](assets/notes/) | Obsidian 笔记与文章配图 |
| [projects](assets/projects/) | 开发项目 Logo、截图、封面，按项目分类 |
| [screenshots](assets/screenshots/) | 日常截图，按年月分类 |
| [images](assets/images/) | 普通图片，按年月分类 |
| [wallpapers](assets/wallpapers/) | 壁纸 |
| [icons](assets/icons/) | 图标 |
| [avatars](assets/avatars/) | 头像 |
| [animations](assets/animations/) | GIF 动图 |
| [videos](assets/videos/) | 小型视频 |
| [inbox](assets/inbox/) | 待分类或日期未知资源 |
| [legacy_images](legacy_images/) | 旧图床迁移说明，不再上传 |
| [docs](docs/) | 管理规范及索引 |

## 上传规则

优先用途分类，其次按时间归档。普通图床默认路径为 `assets/images/YYYY/MM/`；自动命名建议 `YYYYMMDD-HHmmss-随机字符.ext`。项目资料按项目名称分类，不随意修改已经引用的文件路径。完整规则见 [GUIDELINES.md](docs/GUIDELINES.md)。

## 引用方式

Raw 链接格式：

```text
https://raw.githubusercontent.com/Darkspace-As/media_vault/main/<文件路径>
```

Markdown 示例（仅为示例，不代表文件实际存在）：

```markdown
![图片说明](https://raw.githubusercontent.com/Darkspace-As/media_vault/main/assets/images/2026/11/your-image.jpg)
```

HTML 示例：

```html
<img src="https://raw.githubusercontent.com/Darkspace-As/media_vault/main/assets/images/2026/11/your-image.jpg" alt="图片说明" width="600">
```

## 管理文档

| 文档 | 用途 |
| --- | --- |
| [GUIDELINES.md](docs/GUIDELINES.md) | 文件夹用途、命名与上传流程 |
| [INDEX.md](docs/INDEX.md) | 资源分类统计（迁移时快照） |
| [MIGRATION.md](docs/MIGRATION.md) | 旧路径到新路径、文件哈希和迁移记录 |
| [DUPLICATES.md](docs/DUPLICATES.md) | 重复内容记录，原件保留 |

仓库已更名为 media_vault，并将原 image/ 媒体迁移至 assets/；旧目录说明现位于 legacy_images/。旧链接可能失效，请更新上传工具的仓库名及目录配置。GitHub 访问表现取决于网络和平台。

## 隐私与版权

仓库公开，请勿上传私人证件、敏感信息或凭据。媒体权利归各权利人所有；公开存储不代表自由传播或商用授权。

---

<div align="center">

**Media Vault**

Store · Organize · Reference

</div>
