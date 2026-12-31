# Apple Passwords to Samsung Pass

**macOS · v1.2 · 中文界面**

Convert an Apple Passwords CSV directly into an encrypted Samsung Pass v34 file on your Mac. Includes domain deduplication, optional login aliases, notes and TOTP. No network access or pip packages required.

**[下载 Mac 版 v1.2](./Apple-to-Samsung-Pass-v1.2.zip?raw=true)**　·　[查看 Python 源码](./Apple密码转SamsungPass.command)

解压后双击 `Apple密码转SamsungPass.command`，选择 Apple「密码」导出的原始 CSV，预览后按提示设置文件密码。建议使用上面的 ZIP，它保留了脚本的执行权限。

[旧版 v1.1](./Apple-to-Samsung-Pass-v1.1.zip?raw=true) · [仅合并 CSV 的独立工具 v1.2](./Apple-Passwords-CSV-v1.2.zip?raw=true)（生成明文 CSV）

> 本项目为独立工具，与 Apple 或 Samsung 无隶属关系。请先备份手机数据。**不要将 CSV、.spass、验证码二维码或含私人信息的截图上传到 GitHub 或 Issues。**

## 1.2 登录网址补齐

默认开启。先看预览中各主机的新增条数，输入 `2` 可以改为只合并。新增条目只复制用户名与密码，备注和 OTP 留在原条目。补齐是独立副本，修改密码后要分别更新。仅用于直接使用同一密码的账户，不会将 Google 或 Apple 登录凭据转换为第三方密码。

| 识别来源举例 | 补齐的登录入口 |
|---|---|
| [OpenAI](https://help.openai.com/en/articles/4936828-resetting-or-changing-your-chatgpt-password) 的 ChatGPT、旧 chat.openai.com、platform.openai.com、官网及认证页 | chatgpt.com、openai.com、auth.openai.com |
| [Google](https://support.google.com/accounts/answer/76194) 的 mail.google.com、Gmail、YouTube | accounts.google.com |
| [Trello](https://support.atlassian.com/trello/docs/changing-an-email-address/) | id.atlassian.com |
| [Mozilla 附加组件](https://support.mozilla.org/en-US/kb/access-your-add-ons-firefox-accounts) | accounts.firefox.com |
| [Spotify](https://accounts.spotify.com/) 的官网及 open.spotify.com | accounts.spotify.com |
| [Microsoft 个人账户](https://support.microsoft.com/en-us/accounts-billing/manage/how-to-sign-in-to-a-microsoft-account) 新增 Xbox、onedrive.live.com | login.live.com、login.microsoftonline.com、account.microsoft.com |
| [Apple Music 网页版](https://support.apple.com/en-euro/guide/music-web/apdm8de77edb/web) | 沿用 Apple 规则，补缺少的根域，如 www.icloud.com |

表中前五类按完整主机去重，已识别的不同入口不会互相吞掉。只有 chatgpt.com 时新增两条；三个入口已齐时不再添加。platform.openai.com 可以作为来源，不会给每个人都增加开发者平台记录。其余 Steam、小米、Proton、MyDisney、X 和 Wikimedia 沿用原规则。运行 `--list-aliases` 查看全部来源与目标。仅 HTTPS 或无协议标准端口的精确名单主机可触发补齐。同服务同账号的密码或 OTP 冲突时不补齐。一个原有但未识别的子域名也可能阻止该根域的补齐。

## 第一次使用

1. **先保留手机原有 Samsung Pass 数据的备份。** 在 Mac 上从 Apple「密码」导出原始 CSV。输入文件含明文密码，也可能含验证码密钥，请保存在本机私密目录。
2. **双击 `Apple密码转SamsungPass.command`**，选取原始 CSV。无需提前合并或用电子表格打开。Mac 需要可以运行 `/usr/bin/python3` 的 Python 3.9 或更高版本，脚本调用系统 CommonCrypto。
3. **查看预览。** 核对原始条数、减少条数、自动补齐的入口、备注数与 OTP 数。无遗漏时按回车继续。有空网址时输入 `F` 补填。输入 `2` 可关闭或重新启用跨域补齐，再看预览。输入 `Q` 退出。
4. **设置新文件的导入密码。** 输入两次，屏幕不显示字符。工具要求至少 8 位，英文大写、小写、数字和 `!@#$%^&*?` 四类中至少满足三类。建议使用独立的长随机密码。保管好此密码，工具不会保存它。
5. **取出生成的文件。** 比如 `Passwords.csv` 旁会生成 `Passwords.spass`。如有同名文件，依次使用 `Passwords-2.spass`、`Passwords-3.spass`。原 CSV 和已有文件均保留。转换过程中只把加密后的结果写到磁盘。
6. **把新生成的 `.spass` 传到自己的三星手机**，在 Samsung Wallet 的 Samsung Pass 数据导入功能中选择该文件，输入第 4 步设置的密码。若提示清空或覆盖已有数据，先取消并核实。只传加密文件即可。
7. **抽查后再清理。** 核对网站、用户名、多行备注，并在 “Use verification code” 中跟 Apple 原有验证码连续对照两个周期。确认能重新导出。待核实迁移完整后，妥善删除不再需要的明文 CSV 和中转文件，保留所需的安全备份。

## 网址为空时，按 F 在本机补填

逐条输入确认过的登录网站，例如 `account.example.com`。省略协议时默认使用 HTTPS。不要输入密码或带查询参数、临时令牌的链接。未确认的网站请留空，工具不猜测域名。

- 在某行的补填提示中输入 `T`，可以在本机终端显示这一行的标题。它可能含有私人信息，请勿分享截图。工具不会自动用标题填写网址。
- 在补填提示中按回车，保留该行当前状态。输入 `-` 取消该行的补填。输入 `Q` 返回预览，保留本次已填内容。
- 补填只保存在当前运行的内存中。预览会重新计算合并、常用入口和 OTP 数量，已补填的记录同样遵守这些规则。退出后补填不保存，原始 CSV 不变。
- 如果原记录确实没有对应网站，可以保留在 Apple「密码」中，另行手动保存。不要为迁移编造网址。

## 预览中出现提醒时

数字指原 CSV 里该记录的**起始行号**，计算表头及带引号字段内的换行。工具不打印账号、密码、备注或 OTP 密钥。CSV 含嵌入换行时，电子表格的记录序号可能与原文件行号不同。

| 情况 | 默认处理 |
|---|---|
| 必需列缺失、列名重复或 CSV 损坏 | 终止，不写文件 |
| 空网址 | 可以按 `F` 补填，未补填的整条跳过 |
| 空密码、不能识别的网页或保留空值标记冲突 | 标记整条无法写入 |
| 无效 OTP、HOTP、标签冲突或无法映射的 OTP 参数 | 标记该条不能转入 OTP。密码和备注可以单独导入 |
| 额外的非空列 | 标出可能遗漏的行，仅映射已识别字段 |
| 同组出现不同的非空 OTP 或其他扩展字段冲突 | 整组分开保留，不自动给这组补齐登录入口 |

**在主预览页，存在需要跳过的记录、字段或 OTP 时，直接按回车会取消。** 只有明确输入 `P` 才会按标注部分导出。未能写入 OTP 的条目不会借用其他条目的验证码。部分导出后，先保留原始数据并单独处理缺失项。显示已解析的 `uuid` 或共用密钥的统计本身不会要求部分导出。

## 域名、账号和备注

- 读取 UTF-8 CSV，支持 BOM、带引号的逗号、换行和中英文表头。必需列为 `URL`、`Username`、`Password`。可选列为 `Title`、`Notes`、`OTPAuth`。没有验证码列时会提示。
- 使用内置的 [Public Suffix List](https://publicsuffix.org/list/) 快照（2026-12-23，含私有后缀）。可注册域名、用户名、密码三者相同才合并。用户名、密码保留大小写、前后空格和换行。空用户名不触发跨域补齐。
- 例如 `https://account.aa.co.nz/` 与 `https://practicetest.aa.co.nz/` 在账号密码一致时合成 `https://aa.co.nz/`。同一注册域下已知的登录入口优先使用登录主机。IP、内网主机和未知后缀可独立保存，不推测根域。
- 合并、新增及缺少协议的网址默认使用 HTTPS，单独一条原本带协议的网址保留原协议，包括 HTTP。
- 合并时将不同的自定义标题用 ` / ` 连接。不同的非空备注按原顺序保留，重复备注只留一次，之间隔一个空行。写入 Samsung Pass 的 `credential_memo` 字段。
- 支持 13 类服务。除下述按主机匹配的服务，其余按目标根域名检查已有账号。只从原记录补齐，不根据邮箱后缀或相似域名推断。微软组织或通用入口不会自行扩展到个人 `login.live.com`。
- 例如原来只有 `login.live.com` 时，可以额外生成 `login.microsoftonline.com` 和 `account.microsoft.com` 的独立登录记录。自动增加的登录记录仅复制用户名和密码，**不复制备注或 OTP**。如果原 CSV 本来就在不同根域保存了同一个 OTP，则按原登录分别保留，并在预览中提示。
- 每条记录独立可见，`root_id`、`parent_id` 留空。更改密码后请同步检查其他独立记录。相同网站和用户名对应不同密码或不同 OTP 的情况，需留意手机的重复处理提示。

## OTP 支持范围

读取 [Key URI 格式](https://github.com/google/google-authenticator/wiki/Key-Uri-Format) 的 `otpauth://totp/…` 链接。解析标签、服务名和 Base32 密钥，写入手机实测的六字段 JSON。只读取配置，不生成或记录实时验证码。链接缺少服务名时使用标签前缀或最终主机名，缺少账户名时用用户名，用户名也为空时用主机名。

- **默认模式**使用已在本次手机单条样本中验证的 SHA1、6 位、30 秒 TOTP。未指定参数时按这些默认值处理。不会把其他算法或周期强制改成这一组。
- **附加参数** `uuid` 可以和 `secret` 同时存在。自 1.1 版起不把 `uuid` 写入三星的六字段配置或备注。它不参与[标准 TOTP 的计算](https://www.rfc-editor.org/rfc/rfc6238#section-4.2)。仍然检查密钥、标签、重复参数、算法、位数与周期。其他未知参数仍会触发提示。导入后请与原设备连续核对两个周期。
- **扩展模式**可在出现相应提示时输入 `E` 切换，或用 `--extended-totp`。可按原参数写入 SHA256、SHA512、8 位或不同正整数周期。只做过文件结构测试，未验证手机接受这些设置。鉴于早期不兼容的 OTP 写法曾使手机导出失败，扩展参数建议在独立测试库验证后再使用。
- 基于计数器的 HOTP、裸密钥、损坏的链接和不明参数不会当作标准 TOTP 导入。工具只处理 CSV 中已有的信息，不迁移通行密钥、银行卡或没有网址的应用专用登录。

## 可选的终端用法

在工具所在文件夹运行。将示例文件名替换为自己的 CSV 路径。文件密码只能在终端交互输入。

```sh
./Apple密码转SamsungPass.command --self-test
./Apple密码转SamsungPass.command --list-aliases
./Apple密码转SamsungPass.command --dry-run "Passwords.csv"
./Apple密码转SamsungPass.command --no-aliases "Passwords.csv"
./Apple密码转SamsungPass.command "Passwords.csv" -o "SamsungPass.spass"
```

如文件未带可执行权限，也可直接运行以下命令。

```sh
/usr/bin/python3 -I "./Apple密码转SamsungPass.command"
```

## 验证范围

工具生成与 OTP8-D 实测导入样本相同的 v34 表头、35 个字段与表分隔结构。相同虚构输入经整合版处理后，除编号及两个时间戳外，其余 32 个字段均与该样本一致。保存前在内存中进行加密回读，落盘后复核文件内容。独立读取程序已核对模拟 CSV 的字段和备注。未使用个人 CSV，未在手机上实测整合版批量导入；不同版本的 Samsung Pass 可能有不同的限制。

## 格式与数据来源

感谢 [spass-tools](https://github.com/VictorLavalle/spass-tools) 的格式研究。此工具采用实机验证的 v34 登录记录布局。内置的 [Public Suffix List](https://publicsuffix.org/list/) 数据沿用 [MPL 2.0](https://mozilla.org/MPL/2.0/) 授权，快照版本与来源见脚本内注释。
