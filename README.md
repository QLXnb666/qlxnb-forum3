# 2025级三班 · 班级 APP

单页应用，三个域名共用同一套 Supabase 数据。

- `/` 主入口（PWA）：消息 · 朋友圈 · 通讯录 · 我的
- `/forum.html` 注册页
- `/app.html` 旧链接跳转到 `/`

数据存在 Supabase（东京区），前端只走 REST / Storage 的 anon key，没有自建后端。

## 朋友圈背景图

全站共用一张，存在 Storage 的 `post-images/moments_cover.jpg`（固定文件名覆盖上传），
图片地址记在 `app_settings` 表的 `moments_cover` 键里，空值表示用默认渐变。
换图时新图直接盖掉旧图，存储里永远只有这一张；「恢复默认」会把文件一起删掉。
只有账号「钱」在「我的 → 朋友圈背景图」能看到入口。
