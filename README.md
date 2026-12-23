<div align="center">

# 新年营地 · 2027

**一个给朋友们一起跨年的小站** —— 倒计时、照片墙、群聊、许愿、新年签，全在一个页面里。

[![在线访问](https://img.shields.io/badge/🚀_直接打开-新年营地-d62b39?style=for-the-badge)](https://newyear-photo-wall.app.workbuddy.host/?sharecode=XNRXWUIYPZ)

[**👉 点这里直接打开**](https://newyear-photo-wall.app.workbuddy.host/?sharecode=XNRXWUIYPZ)

</div>

---

## 🔗 直达链接

> 链接末尾的 `?sharecode=XNRXWUIYPZ` 必须保留，否则会被网关拦下。

| 页面 | 链接 |
|---|---|
| 🏠 首页（倒计时 · 烟花 · 灯笼） | https://newyear-photo-wall.app.workbuddy.host/?sharecode=XNRXWUIYPZ |
| 📸 照片墙 | https://newyear-photo-wall.app.workbuddy.host/?sharecode=XNRXWUIYPZ#wall |
| 🎋 许愿 · 新年签 | https://newyear-photo-wall.app.workbuddy.host/?sharecode=XNRXWUIYPZ#wish |
| 💬 新年群聊 | https://newyear-photo-wall.app.workbuddy.host/?sharecode=XNRXWUIYPZ#chat |
| 🔑 登录 / 注册 | https://newyear-photo-wall.app.workbuddy.host/?sharecode=XNRXWUIYPZ#login |

---

## ✨ 功能一览

### 🏠 跨年夜
- 2027 倒数，天 / 时 / 分 / 秒四张白瓷卡片，数字翻牌
- 红灯笼、生肖羊徽章、飘落红梅瓣 + 雪花、点击放烟花
- **服务端时间校准**，每台设备看到的是同一个倒计时
- **零点仪式**：最后 10 秒全屏同屏倒数，零点烟花齐发并定格「新年快乐」，再把当时在线的人头像拼成一张**跨年合影**贴到照片墙（全站只传一张）

### 📸 照片墙
- 免登录就能看；登录后上传照片 / 视频 / 语音祝福（最长 10 秒）
- 图片自动压成 WebP，长边 1600px，缩略图 560px，双通道并发上传
- 按日期分组、每页 24 张、加载更多
- 照片可**点赞**、**评论**，可生成 1080×1440 的**分享海报**（含二维码）
- 「我的资料」里可**导出我的照片**（zip 打包下载原图）、生成 **年度报告** 长图

### 💬 新年群聊
- 3 秒自动同步，顶部显示「N 人在线」
- 4 秒发言限流防刷屏，快捷表情栏，消息可点赞
- 头像 / 昵称自定义，改了之后历史消息也会跟着变

### 🎋 许愿墙 · 时间胶囊
- 写下愿望挂在营地夜空里，可点赞
- **时间胶囊**：选「封存 1 个月 / 半年 / 1 年」再发送，到点之前谁都看不到，到期自动解锁出现

### 🎲 新年签
- 许愿页右上角「抽新年签」，28 条签文，上上签 / 上签 / 中签
- **一天一签**（按北京时间零点刷新），当天再抽还是同一支

### 👤 账号
- 自建账号：**名字 + 密码**即可注册，第一次进入自动注册，之后同名同密码直接登录
- 一个账号照片墙、群聊、许愿通用；登录状态存在本机
- 密码加随机盐 SHA-256 存储，前端拿不到密码哈希

### 🛡️ 管理员模式
- 在首页**连点左上角灯笼 3 下** → 输入管理密码
- 查看全站用户与统计，删除任意照片 / 聊天 / 评论
- **回收站**：误删的内容可恢复，也可彻底删除
- 密钥错误 5 次锁定 10 分钟

---

## 📂 目录结构

```
.
├── index.html          # 整个应用（HTML + CSS + JS 全在这里，无构建步骤）
├── assets/             # 雪景背景、雪人、红梅、生肖视频等素材
└── .gitignore
```

## 🚀 本地运行

不需要安装任何依赖，直接双击 `index.html` 即可；想用本地服务：

```bash
python -m http.server 8080
# 打开 http://127.0.0.1:8080/index.html
```

> 需要联网：页面通过 CDN 加载云 SDK、二维码、JSZip，数据存在云端 PostgreSQL。

## ⚙️ 技术说明

- **形态**：单文件静态页 + 云数据库（PostgreSQL），无框架、无打包
- **数据表**：`wall_users`、`wall_media`、`wall_messages`、`wall_comments`、`wall_wishes`、`wall_likes`、`wall_draws`、`wall_fortunes`、`wall_events`、`wall_admin_sessions`、`wall_admin_guard`
- **写入安全**：所有增删改走 `SECURITY DEFINER` 数据库函数，校验会话 token 后再执行；客户端对表只有受限读权限
- **软删除**：照片 / 消息 / 愿望 / 评论删除只打 `deleted_at` 标记，管理员可在回收站恢复
- **存储上限**：单条媒体 4.2MB（语音 1.8MB），照片 / 视频以 base64 存入数据库字段
- **适配**：桌面与移动端（窄屏底部四标签导航），支持安全区 `env(safe-area-inset-*)`

---

<div align="center">

**2027 新年营地** · 跨年前的最后一段路，一起走完

</div>
