# Bitwarden Vault Cleaner · 密码库整理助手

**v1.0.0** · 简体中文 / English · 单文件离线使用 · No installation

[在线打开 / Open online](https://lijuy.github.io/bitwarden-vault-cleaner/) · [下载 HTML / Download HTML](https://github.com/lijuy/bitwarden-vault-cleaner/releases/latest/download/bitwarden-vault-cleaner.html) · [English guide](#english)

## 中文指南

在线版可用模拟数据体验。处理真实密码库时，建议下载并核验 HTML 后断网打开。

在本地整理 Bitwarden 和 Vaultwarden 的未加密 JSON 导出文件。无需安装，打开 HTML 后可断网使用，右上角可切换语言。

1. 备份原始保险库。在可信电脑上打开 `bitwarden-vault-cleaner.html`，选择完整的未加密 JSON 文件。
2. 查看统计和网址清单，逐组合并或点击「合并全部安全组」。内容完全相同的登录项保留最新整条记录，仅忽略 ID、创建和修改时间。
3. 逐组检查密码、文件夹和通行密钥差异。密码默认隐藏，点击后显示 30 秒。勾选移除会删除整个条目，可在当前页面撤销。
4. 如需整理验证码，选择独立验证码并核对目标账号和网址。已有密钥不会被覆盖，独立记录默认保留。也可导入 Google Authenticator 转移数据、otpauth 链接或 CSV / JSON。二维码图片识别需要浏览器支持 BarcodeDetector。
5. 导出新 JSON，先在空的测试库核验。直接导入已有数据的保险库可能产生重复项。

### 合并边界

- 不同子域名、端口、路径、查询参数、片段或匹配设置分别保留。一个条目的网址清单即使包含另一条的全部网址，两者也会分开。
- 对普通登录项，完整网址清单可忽略排列顺序。账号、密码及关键字段相同的安全组可汇总备注和收藏。缺少网址或账号的记录只有内容完全相同才会自动去重。
- 仅处理登录项，其他类型随原文件导出。请另行核对附件、通行密钥和组织条目。此工具不能解密加密导出文件。

**请勿将保险库、验证码、明文 JSON 或带真实账号的截图上传至 GitHub。** 页面不调用外部服务，不写入浏览器持久存储。导出文件仍为明文，请妥善保管。

## English

Try the online version with sample data. For a real vault, download and verify the HTML file, then open it offline.

Clean up unencrypted Bitwarden or Vaultwarden JSON exports in a single offline HTML file. Use the top-right language button to switch languages.

1. Back up the original vault. Download `bitwarden-vault-cleaner.html` and open it locally on a trusted computer. Choose a full plaintext JSON export.
2. Review the counts and merge safe groups. Identical copies keep the entire most recently modified entry. Only the item ID and creation and revision dates are ignored. Creation time breaks ties, then original file order.
3. Review conflicts individually. Passwords stay hidden until revealed for 30 seconds. Removing an entry removes all its fields. Undo is available within the current session.
4. Optionally link standalone authenticator codes to logins with empty authenticator fields. Verify the account and site before confirming. The source is kept by default. Google Authenticator transfer data, otpauth links, CSV and JSON are supported. QR image scanning requires BarcodeDetector.
5. Export a new JSON and verify it in an empty test vault first. Importing into a populated vault may create duplicates.

### Matching and privacy

Separate subdomains, ports, paths, query strings, fragments and URL match settings stay separate. URL lists must match in full, even if one list contains the other. For ordinary logins with matching credentials and key fields, URL order can differ and notes and favorites can be combined. Incomplete accounts only merge automatically when otherwise identical.

Only login items are processed. Verify attachments, passkeys and organization items separately. Encrypted exports cannot be opened. The page makes no external requests and does not persist vault data in browser storage. Both input and output contain plaintext secrets. **Never post vault files, authenticator codes or real account screenshots in this repository or its issues.**

Independent project. Not affiliated with Bitwarden or Vaultwarden.
