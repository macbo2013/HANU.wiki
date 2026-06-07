# HANU Wiki

HANU 是一个基于 **PHP + MySQL** 的轻量级社交系统，支持安装向导、动态、好友、私信、群聊、板块、签到、积分、称号、多语言、WAF 安全拦截、外链安全跳转、后台管理和 GitHub 更新检测。

当前版本：

```text
HANU V9 第二代公测版 修复版
版本号：1.0.1-beta.3
建议 Release Tag：v1.0.1-beta.3
```

---

## 1. 项目简介

HANU 的目标是做一个可以独立部署的社交系统，适合个人站长、公测项目、小型社区和兴趣圈子使用。

它不是静态网页，而是完整的后端系统，需要服务器支持：

```text
PHP
MySQL / MariaDB
Nginx 或 Apache
```

GitHub 用于：

```text
展示源码
发布版本
管理更新记录
让用户下载完整安装包
```

服务器用于：

```text
真正运行 HANU
保存用户、动态、群聊、图片、视频等数据
```

---

## 2. 功能列表

### 用户系统

* 用户注册
* 用户登录
* 用户资料页
* 用户头像上传
* 头像自动裁切
* 个性签名
* 主题切换
* 用户等级
* 用户积分
* 用户称号

### 社交功能

* 动态发布
* 图片动态
* 视频动态
* 好友系统
* 私信聊天
* 群聊
* 群聊密码保护
* 群号加入
* 通知系统

### 内容系统

* 板块系统
* 板块详情页
* 动态归属板块
* 外链自动识别
* 外链安全中间页

### 签到与成长

* 每日签到
* 签到积分
* 连续签到奖励
* 积分等级
* 称号中心
* 管理员自定义称号

### 后台管理

* 用户管理
* 封禁用户
* 解封用户
* 重置 WAF
* 创建板块
* 创建成员组
* 创建称号
* 查看 WAF 日志
* 查看外链访问日志
* 站点名称修改
* 站点公告修改
* 反馈邮箱设置
* 更新中心

### 安全系统

* WAF 拦截
* WAF 专用拦截页
* WAF 日志记录
* 外链安全跳转
* 外链访问日志
* 违规自动封禁策略

---

## 3. 目录结构

```text
index.php              安装器入口
source/                正式源码目录
language/              语言包目录
ICO/                   默认图标目录
install.sh             Linux 环境检测与安装脚本
update.sh              保留数据更新脚本
VERSION                当前版本号
VERSION.json           当前版本信息
README.md              项目说明
README_V9_HOTFIX.md    V9 修复说明
```

安装完成后，正式程序会从 `source/` 复制到网站根目录。

---

## 4. 环境要求

推荐环境：

```text
PHP 7.4+
MySQL 5.7+ / MariaDB
Nginx / Apache
Linux 服务器
```

PHP 扩展建议开启：

```text
pdo
pdo_mysql
gd
mbstring
curl
zip
xml
```

如果没有 `mbstring`，HANU 已经做了兼容处理，但仍然建议开启。

如果没有 `gd`，头像裁切和图片处理可能受影响。

---

## 5. 安装方式

### 方法一：网页安装

把项目上传到网站根目录，目录结构应类似：

```text
index.php
source/
language/
ICO/
install.sh
update.sh
VERSION
VERSION.json
README.md
```

然后访问：

```text
http://你的域名/
```

或：

```text
http://服务器IP/
```

进入安装器后按步骤填写：

```text
数据库地址
数据库端口
数据库名称
数据库用户名
数据库密码
管理员账号
站点名称
默认主题
```

安装完成后，按照提示删除安装相关目录：

```text
source/
language/
README.md
```

注意：不要删除正式运行的 `index.php`。

---

### 方法二：Linux 脚本安装

服务器执行：

```bash
wget https://raw.githubusercontent.com/macbo2013/HANU/main/install.sh
sudo bash install.sh
```

脚本会先检测环境：

```text
Nginx
Apache
PHP
PHP-FPM
MySQL / MariaDB
Git
Unzip
Curl
PHP 扩展
```

如果检测不通过，会提供选择：

```text
1. 自动安装推荐环境
2. 跳过环境安装，只部署代码
3. 查看手动安装或面板安装建议
4. 重新检测
```

---

## 6. 数据库配置说明

安装器里常见填写方式：

```text
数据库地址：localhost
数据库端口：3306
数据库名称：你的数据库名
数据库用户名：你的数据库用户
数据库密码：你的数据库密码
数据表前缀：hanu_
```

如果你的服务器面板自动加前缀，要填写完整名称，例如：

```text
数据库名称：abc_hanu
数据库用户：abc_hanu
```

不要只填：

```text
hanu
```

---

## 7. 更新机制

HANU 内置更新中心：

```text
/app/update.php
```

只有管理员可以访问更新中心。

普通用户不会看到更新提醒。

更新不是强制更新，管理员可以选择：

```text
立即查看
稍后更新
今天不再提醒
```

更新中心会检测 GitHub 上的最新 Release 或 `VERSION.json`。

---

## 8. 如何发布新版本

每次发布新版本时，建议这样做：

### 第一步：修改版本文件

修改：

```text
VERSION
VERSION.json
source/VERSION
source/VERSION.json
```

例如：

```text
1.0.1-beta.3
```

`VERSION.json` 示例：

```json
{
  "name": "HANU",
  "version": "1.0.1-beta.3",
  "version_label": "HANU V9 第二代公测版 修复版",
  "channel": "public-beta",
  "min_php": "7.4.0",
  "requires_migration": true,
  "release_url": "https://github.com/macbo2013/HANU/releases",
  "notes": [
    "修复更新中心函数重复声明",
    "修复群聊发送消息",
    "新增群聊密码保护",
    "调整板块入口"
  ]
}
```

### 第二步：上传源码到 GitHub 仓库

上传时不要上传外层文件夹。

应该上传文件夹里面的内容：

```text
index.php
source/
language/
ICO/
install.sh
update.sh
VERSION
VERSION.json
README.md
```

### 第三步：创建 Release

进入 GitHub 仓库：

```text
Releases
Draft a new release
```

填写：

```text
Tag：v1.0.1-beta.3
Title：HANU V9 第二代公测版 修复版
Description：填写更新说明
```

Release 附件可以上传：

```text
HANU_V9_1_hotfix_full.zip
HANU_V9_1_hotfix_files.zip
```

---

## 9. 如何更新已安装站点

进入网站根目录：

```bash
cd /www/wwwroot/你的站点目录
sudo bash update.sh
```

更新脚本会保留：

```text
config/config.php
data/
ICO/
```

这些内容不会被覆盖：

```text
数据库配置
用户头像
用户上传图片
用户上传视频
站点图标
缓存数据
```

更新后建议执行数据库迁移：

```bash
php cli/migrate.php
```

迁移只会：

```text
创建缺失的新表
添加缺失的新字段
写入必要的新设置
```

不会：

```text
清空用户数据
删除旧表
重建数据库
覆盖 config/config.php
删除 data/
```

---

## 10. WAF 安全系统

HANU 内置基础 WAF。

拦截内容包括：

```text
<script>
javascript:
onerror=
onload=
onclick=
union select
information_schema
drop table
sleep()
../
```

触发 WAF 后会进入：

```text
/app/waf_block.php
```

WAF 会记录：

```text
触发用户
IP 地址
触发规则
提交内容片段
触发时间
```

管理员可以在后台查看 WAF 日志。

---

## 11. WAF 处罚规则

默认策略：

```text
当天触发 5 次：封禁 1 小时
解封后再次触发：封禁 1 周
之后再次多次触发：封禁 1 个月
再犯：封禁 1 年
再犯：永久封禁
```

管理员可以在后台执行：

```text
解封
重置 WAF
```

---

## 12. 外链安全跳转

用户发布内容中如果包含链接，例如：

```text
https://example.com
```

系统会自动显示为蓝色链接。

点击后不会直接跳转，而是进入外链安全中间页：

```text
/app/outbound.php
```

用户可以选择：

```text
继续访问
取消访问
```

管理员后台会记录外链访问日志。

---

## 13. 群聊说明

群聊支持：

```text
创建群聊
加入群聊
群号加入
群聊消息
群聊密码保护
```

创建群聊时可以设置密码：

```text
留空：公开群
填写密码：密码群
```

加入密码群时必须输入正确密码。

---

## 14. 板块说明

板块页面：

```text
/app/boards.php
```

板块详情：

```text
/app/boards.php?id=板块ID
```

板块列表使用按钮进入：

```text
进入板块
```

管理员可以在后台创建新板块。

---

## 15. 常见问题


---

### 1. update.php 报 shell() 不存在

报错：

```text
Call to undefined function shell()
```

原因：

```text
app/update.php 没有加载 includes/layout.php
```

修复：

```php
require_once __DIR__ . '/../includes/layout.php';
```

---

### 2. about.php 报 hanu_current_version() 不存在

报错：

```text
Call to undefined function hanu_current_version()
```

原因：

```text
about.php 没有加载 includes/update.php
```

修复：

```php
require_once __DIR__ . '/../includes/update.php';
```

---

### 4. 页面重定向太多

可能原因：

```text
Cookie 异常
用户被封禁
安装锁异常
config/config.php 缺失
data/install.lock 异常
```

建议：

```text
清理浏览器 Cookie
检查 config/config.php
检查 data/install.lock
在数据库里解除封禁状态
```

---

### 5. 群聊发不了消息

先确认：

```text
是否已经运行 php cli/migrate.php
是否存在 group_messages 表
是否已经加入该群
是否触发 WAF
浏览器控制台是否有 JS 报错
```

V9 beta.3 已加入普通表单兜底，不完全依赖 JS。

---

## 16. GitHub 使用建议

仓库 `main` 分支放源码。

Releases 放正式版本。

推荐结构：

```text
main 分支：最新源码
Releases：历史版本
Tags：版本快照
```

发布版本时：

```text
1. 上传新版源码到 main
2. 修改 VERSION / VERSION.json
3. Commit changes
4. 创建 Release
5. Tag 使用 v1.0.1-beta.3 这种格式
6. Release 附件上传 zip
```

不要每次都使用同一个 tag。

正确 tag 示例：

```text
v1.0.0-beta.1
v1.0.1-beta.1
v1.0.1-beta.2
v1.0.1-beta.3
```

---

## 17. 公测反馈

默认反馈邮箱：

```text
qm66668888@qq.com
```

建议反馈时包含：

```text
HANU 版本号
服务器环境
PHP 版本
MySQL 版本
报错截图
复现步骤
相关 URL
```

---

## 18. 当前 V9 beta.3 修复内容

版本号：

```text
1.0.1-beta.3
```

主要修复：

```text
修复 update.php 函数重复声明
修复 about.php 版本函数问题
修复群聊发不了消息
新增群聊密码保护
板块列表改成按钮进入
删除板块多余提示文字
继续兼容旧数据库迁移
```

---

## 19. 后续计划

计划中的功能：

```text
历史版本中心
可视化更新日志
后台一键备份
更多主题
更完整的多语言
更强的 WAF 规则
群聊管理增强
帖子评论系统增强
移动端体验优化
```

---

## 20. 重要提醒

更新前一定要备份：

```text
网站文件
数据库
config/config.php
data/
ICO/
```

不要在未备份的情况下直接覆盖线上站点。

