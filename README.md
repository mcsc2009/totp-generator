# TOTP 密码生成器

一个纯前端、本地运行的 TOTP（基于时间的一次性密码）验证码生成器。所有计算都在浏览器本地完成，**不联网、不上传任何数据**，并支持主密码加密存储。

## 🔐 关于演示网站

本项目在开发过程中，使用 [newikidot](https://newikidot.traesite.cn) 作为真实的 TOTP 双因素登录平台完成了端到端实测：导入网站下发的 otpauth 密钥后，本工具生成的 6 位动态码可成功登录该网站。

- 演示站点：**[https://newikidot.traesite.cn](https://newikidot.traesite.cn)**
- 源码仓库：[github.com/mcsc2009/newikidot](https://github.com/mcsc2009/newikidot)

## ✨ 功能特性

- **本地计算**：基于 Web Crypto API 实现 RFC 6238 / RFC 4226 标准算法，全程在本地计算验证码
- **主密码加密**：使用 PBKDF2（25 万次迭代）派生密钥 + AES-GCM 加密账户数据，密钥不明文落盘
- **otpauth:// 导入**：批量粘贴迁移链接自动解析账户名、密钥、issuer、算法、位数、周期；支持二维码扫描（浏览器支持时）
- **一键跳转网站**：为账户配置网站网址后，验证码旁显示「打开网站」按钮，点击即可跳转登录
- **搜索与分组**：按名称/分组实时搜索，按分组标签筛选账户
- **暗色模式**：浅色 / 深色 / 跟随系统三态切换
- **PWA 支持**：可添加到主屏幕独立运行，支持离线缓存
- **导出备份**：一键导出 JSON 备份文件，方便迁移或留存
- **单文件部署**：所有 HTML / CSS / JavaScript 内联在单个 `index.html` 中，零外部依赖

## 🚀 使用方法

1. 下载本仓库的 `index.html`（或直接打开 [Raw 文件](https://raw.githubusercontent.com/mcsc2009/totp-generator/main/index.html)）
2. 双击 `index.html` 用浏览器打开即可使用，无需服务器
3. 首次使用设置主密码，之后添加账户或从 otpauth 链接导入
4. 验证码每 30 秒自动刷新，点击「复制」即可填入目标网站

## 🔧 技术说明

- **TOTP 算法**：RFC 6238，HMAC-SHA1 / SHA-256 / SHA-512，支持 6/8 位与自定义周期
- **Base32 解码**：自动处理空格、连字符与填充字符
- **加密方案**：PBKDF2-SHA256（250000 迭代）+ AES-GCM-256，随机 salt 与 IV
- **数据存储**：加密后仅保存在浏览器 localStorage，主密码丢失无法恢复

## ⚠️ 安全提示

- 主密码忘记后**无法恢复**，请务必牢记
- 数据仅存于当前浏览器，清理缓存或换设备前请先导出备份
- 请在可信设备上使用，避免在公共电脑上保存敏感账户

## 📄 许可协议

本项目基于 [Apache License 2.0](LICENSE) 开源。
