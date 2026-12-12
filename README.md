# 2025级三班 · 班级 APP

单页应用，三个域名共用同一套 Supabase 数据。

- `/` 主入口（PWA）：消息 · 朋友圈 · 通讯录 · 我的
- `/forum.html` 注册页
- `/app.html` 旧链接跳转到 `/`

数据存在 Supabase（东京区），前端只走 REST / Storage 的 anon key，没有自建后端。
