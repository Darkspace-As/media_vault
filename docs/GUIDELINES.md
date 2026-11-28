# 资源管理规范 / Guidelines

## 目录分类

| 目录 | 放什么 | 如何存放 |
| --- | --- | --- |
| assets/notes/obsidian/ | Obsidian 笔记配图 | 按主题或 YYYY/MM 存放 |
| assets/notes/articles/ | 博客及文章配图 | 按文章英文标识或 YYYY/MM 存放 |
| assets/projects/ | 项目 Logo、界面截图、宣传图 | 按项目名称建子目录；发布后的图片名称应保持稳定 |
| assets/screenshots/ | 非项目的日常截图 | YYYY/MM/ |
| assets/images/ | 普通图片、用途尚未确认但日期可识别的图片 | YYYY/MM/ |
| assets/wallpapers/ | 手机、电脑壁纸 | 按主题或 YYYY/MM/ |
| assets/icons/ | 图标、SVG 等 | 按项目或主题 |
| assets/avatars/ | 头像 | 按主题或 YYYY/MM/ |
| assets/animations/ | 普通 GIF 动图 | YYYY/MM/ |
| assets/videos/ | 小型视频 | YYYY/MM/ |
| assets/inbox/ | 暂未确认用途或日期的文件 | 新上传按 YYYY/MM/，无可靠日期放 undated/ |
| legacy_images/ | 旧路径迁移说明 | 不再上传 |
| docs/ | 管理文档 | 规范、索引、迁移清单与重复记录 |

优先按用途分类，再按时间归档。项目截图归 projects，而不是 screenshots；笔记插图归 notes。用途不明时不要凭文件名猜测具体主题。目录与文件采用小写英文、数字、短横线（历史说明目录 legacy_images/ 例外）；年月用四位年份和两位月份。

## 文件命名

自动上传：YYYYMMDD-HHmmss-随机字符.ext；可加毫秒或短内容哈希，避免同名。
有明确用途：dashboard-v1.webp、logo.png、wallpaper-mountain-01.jpg 等。
只有日期时：YYYYMMDD-短哈希.ext，不补造时间。
已发布资源不要覆盖、移动或重命名；新版另建文件。

## 上传流程

1. 确认内容可公开且有权存储。
2. 选择用途目录；无法判断时使用 inbox。通用自动上传默认 assets/images/YYYY/MM/。
3. 采用统一文件名并检查同名和重复内容。
4. 上传后复制实际 Raw 链接；不要引用 .gitkeep。
5. 发布前确认链接能打开；今后移动或删除前检查所有外部引用。

推荐体积：普通图片 500 KB、高清图片 2 MB、GIF 5 MB、短视频 10 MB 以内（个人建议，不是 GitHub 官方限制）。优先 WebP；大型视频宜使用专门对象存储。不要为满足建议而擅自压缩已有原件。

Git 不记录空目录，因此用 .gitkeep 占位；不属于媒体资源。日期自动化变量按实际上传工具配置。索引和迁移记录目前为手工快照，不会自动更新。

## 安全

仓库公开，禁止上传私密截图、证件、凭据和未经授权的媒体；删除文件不会自动清除 Git 历史。不要将 GitHub 当作具有 SLA 的 CDN。
