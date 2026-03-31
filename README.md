# 微博自动签到

基于 GitHub Actions 的微博超话自动签到工具，每天北京时间 8:00 自动完成签到。

## 功能特性

- ⏰ 定时自动签到（每天北京时间 8:00）
- 🔧 支持手动触发
- 📧 邮件通知签到结果
- 🍪 Cookie 登录，无需密码
- 🐳 基于 Selenium 的无头浏览器
- ✅ 准确判断签到状态，避免重复签到

## 项目结构

```
weibo-signin/
├── .github/workflows/sign.yml    # GitHub Actions 定时任务配置
├── sign.py                        # 签到主脚本
└── README.md                      # 说明文档
```

## 快速开始

### 1. Fork 本仓库

点击右上角的 Fork 按钮，将仓库复制到你的 GitHub 账号下。

### 2. 配置 Secrets

进入仓库的 **Settings → Secrets and variables → Actions**，添加以下 Secrets：

| Secret 名称 | 说明 | 示例 |
|------------|------|------|
| `WEIBO_COOKIE` | 微博登录 Cookie（含 SUB 字段） | `SUB=_2A25Eu...; SUBP=...` |
| `EMAIL_USER` | 发件邮箱 | `123456@qq.com` |
| `EMAIL_PASS` | 邮箱授权码（非登录密码） | `abcdefghijklmn` |
| `NOTIFY_EMAIL` | 收件邮箱 | 可留空，默认使用发件邮箱 |

### 3. 获取微博 Cookie

1. 使用 Chrome 浏览器登录 [weibo.com](https://weibo.com)
2. 按 F12 打开开发者工具 → Network 标签
3. 刷新页面，找到任意请求，查看 Request Headers 中的 `Cookie`
4. 复制包含 `SUB`、`SUBP`、`SCF` 等关键字段的 Cookie 字符串

> ⚠️ **重要**：Cookie 有效期约 1 个月，失效后需要重新获取并更新 Secret

### 4. 获取邮箱授权码

**QQ 邮箱**：
1. 登录 QQ 邮箱 → 设置 → 账户
2. 开启「POP3/IMAP/SMTP服务」
3. 生成 16 位授权码

**163 邮箱**：
1. 登录 163 邮箱 → 设置 → POP3/SMTP/IMAP
2. 开启服务并获取授权码

### 5. 验证配置

进入仓库的 **Actions** 标签页，点击「微博签到」工作流，然后点击「Run workflow」手动触发测试。

## 运行日志示例

```
开始签到 - 2026-03-22 13:07:56
访问: https://weibo.com/p/10080801cfe03f62bd4032bff8cb8607eb17e0/super_index
签到按钮文字: 签到
已点击签到按钮
签到后按钮文字: 已签到
✅ 签到成功!
```

## 工作原理

1. **定时触发**: GitHub Actions 按 cron 表达式定时执行
2. **环境准备**: 安装 Chrome 浏览器和 Selenium
3. **Cookie 登录**: 使用预设 Cookie 自动登录微博
4. **页面访问**: 访问目标超话页面
5. **签到操作**: 定位签到按钮并点击
6. **结果验证**: 检查按钮文字变化确认签到成功
7. **结果通知**: 发送邮件通知签到结果

## 资源消耗

| 项目 | 免费额度 | 实际使用 | 占比 |
|------|----------|----------|------|
| GitHub Actions 时长 | 2000分钟/月 | 约 90分钟/月 | 4.5% |
| 存储空间 | 500MB | < 1MB | 忽略 |

完全在 GitHub 免费额度内，无需担心费用问题。

## 维护建议

- 🔄 **Cookie 更新**：Cookie 有效期约 1 个月，失效后重新获取并更新 Secret
- 🔧 **页面改版**：若微博页面改版导致选择器失效，调整 `sign.py` 中的 CSS 选择器
- 📊 **状态监控**：登录 GitHub Actions 查看历史运行日志，确认每日签到状态
- 📧 **邮件检查**：定期检查邮件通知，及时发现签到异常

## 故障排查

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 未找到签到按钮 | 页面结构变化 | 更新 CSS 选择器 |
| Cookie 失效 | 登录过期 | 重新获取 Cookie |
| 邮件发送失败 | 授权码错误或过期 | 检查邮箱授权码 |
| 签到后状态未变 | 网络延迟或页面未刷新 | 增加等待时间 |

## 技术栈

- Python 3.11
- Selenium WebDriver
- GitHub Actions
- SMTP 邮件服务

## License

MIT License
