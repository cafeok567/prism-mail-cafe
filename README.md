# prism-mail-cafe

自建信箱的保活存档：基于开源 [PrismMail](https://github.com/ashvvvvv/prism-mail)（MIT）的自用改动 + 信箱管理界面规格。

## 内容
- `patches/` — 对上游的改动补丁（新建邮箱按钮常显「管理信箱」）
- `docs/mailbox-ui-spec.md` — 信箱管理界面规格（大字体、菜单全摆明面）
- `deploy/` — 脱敏部署示例（Caddy 反代、证书同步），域名均为 `mail.example.com` 占位，部署时替换成自己的域名

## 说明
- 真实域名、IP、邮箱、密码、密钥均已去除，只留占位符
- 上游同步关系保留在原 fork，本仓库只存改动与规格，不含数据库/日志/备份
- 邮件收发由 Postfix + Dovecot + Rspamd 承担，PrismMail 是网页管理台
