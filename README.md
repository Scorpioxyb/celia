<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/celia-lockup-dark.svg"><img src="assets/celia-lockup-light.svg" alt="Celia" width="320"></picture></p>

<p align="center"><b>外贸业务员的客户开发与跟进工作台</b><br>数据留在你的 Mac 上，AI 助手帮你研究客户、写邮件并发出、提醒跟进——做过的每件事都有记录，可以撤销。</p>

<p align="center"><a href="../../releases/latest"><b>下载 Celia（macOS · Apple 芯片）</b></a> · <a href="https://github.com/Scorpioxyb/celia/releases/tag/web-v0.0.9.35"><b>网页版（Windows / Mac）</b></a> · <a href="GUIDE.md">使用指南</a> · <a href="INSTALL.md">安装说明</a> · <a href="PRIVACY.md">数据与隐私</a> · <a href="FAQ.md">常见问题</a></p>

---

## 界面一览

<p align="center"><img src="assets/screenshots/graphite-today.png" alt="今天：问候和今天的一句话，待处理、到期跟进、新询盘" width="880"></p>

<table>
<tr>
<td width="50%"><img src="assets/screenshots/graphite-customers.png" alt="客户列表与客户抽屉"><br><sub>客户：序列进度、下次跟进、最近互动</sub></td>
<td width="50%"><img src="assets/screenshots/graphite-inquiry-board.png" alt="询盘看板"><br><sub>询盘与报价：按阶段看板，金额按币种分别合计</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/graphite-pending-mail.png" alt="邮件草稿和起草依据"><br><sub>邮件草稿：写明依据和发送回执</sub></td>
<td><img src="assets/screenshots/graphite-assistant.png" alt="助手的客户研究卡"><br><sub>助手：研究结论带来源，待核实项单独标出</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/graphite-customer-detail.png" alt="客户详情"><br><sub>客户详情：邮件、任务、研究按时间排在一条线上</sub></td>
<td><img src="assets/screenshots/graphite-settings-appearance.png" alt="设置里的主题选择"><br><sub>设置：五套主题，标志随主题变化</sub></td>
</tr>
</table>

<p align="center"><img src="assets/screenshots/ink-today.png" alt="墨夜主题" width="430"> <img src="assets/screenshots/ember-today.png" alt="橙灰主题" width="430"></p>

<sub>以上截图中的公司、联系人、询盘和邮件均为虚构示例数据（网址为保留域名 example.test），不是真实客户，也不是真实的模型输出。</sub>

---

## Celia 是什么

Celia 是一个装在 Mac 上的桌面应用，为制造业外贸业务员设计，一个人就能用。它把每天最耗时间的几件事放在一处：找新客户、跟进老客户、回询盘、做报价。

- **今天**：一句给你打气的话，加上今天该跟进谁、有哪些事待处理、有哪些新询盘，一屏看完。打开「每日跟进」后，助手每天早上把跟进草稿写好放在这里，你看过再发。
- **客户**：客户库、联系人、往来记录和跟进任务；一家客户的邮件、回复、研究笔记和待办按时间排在同一条线上。
- **询盘与报价**：看板显示每个询盘走到哪一步、哪些停滞了，没填金额的询盘显示当前那一版报价；金额按币种分别合计，不跨币种相加。每周一自动生成周报。
- **跟进序列**：把你固定的跟进节奏（简单介绍 → 工厂介绍 → 发 presentation → 问最近有没有项目 → 发证书 → 发质检资料）做成六步序列，到期提醒，客户回复后自动暂停。步骤和间隔天数都可以修改。
- **开发**：研究过的公司、联系人线索、批量研究与导入审查。
- **助手 Celia**：研究一家公司、查找有来源的联系人、起草跟进邮件、按你给的汇率换报价币种。每条结论带来源标签，依据不足时会直接说明。跟它说「记住：……」，它会记进「业务记忆」，之后写信、评估客户时会读到。
- **在其他 AI 工具里用**：可以把 Celia 接到 Codex 这类工具里查客户、写信；联系人只以编号交出去。
- **扩展**：管理 Celia 使用的技能（如客户画像、开发信写法、工厂能力档案）和它连接的外部能力（邮箱、专用浏览器、公开网页读取）。
- **主题和语言**：设置 → 外观与语言 里可以切换五套配色（石墨、墨夜、橙灰、酒红灰、雾蓝灰），界面里的标志随之变化；也可以把界面换成英文（0.0.9.7 起，默认跟随系统语言；0.0.9.9 起提示、导出和官方技能也有英文；0.0.9.10 起这一类叫「外观与语言」）。

## 它怎么对待你的数据和你的客户

- **客户资料保存在你自己的电脑上**（`~/.celia`），没有账号，也没有 Celia 的服务器。助手调用模型时，对话内容会发给你自己选的模型服务（邮箱和电话以编号代替）。
- **助手把活准备好，发不发由你说了算。** 让它「先写给我看」，你看过再发；说「写好就发」，它就直接发出。每日跟进的草稿和开发任务写的信总是等你看过再发。发出的都记在客户时间线里；删除的客户进客户回收站，可以恢复；随时可以暂停助手。领英账号风险自担。
- **助手整理的客户资料直接保存在本机**，客户时间线里留有记录，可以撤销。
- **新版本由你确认，快速更新自动送达。** 默认每天自动检查一次是否有新版本（只读取发布信息，不带客户资料和密钥，可在设置里关闭）；完整新版本的下载与安装必须由你查看说明并点击确认，更新包有签名和哈希校验，失败会自动回到上一版。0.0.9 起的快速更新默认自动下载、下次打开生效，只换运行部分、不动资料，出错自动退回，也可以在设置里关掉。
- 详细说明见 [数据与隐私](PRIVACY.md)。

## 需要你自己准备的

- 一台 **Apple 芯片 Mac**（M 系列）。
- 一个 **大模型服务的 API key**（助手功能需要）。设置 → 连接 → 模型服务 里内置了 DeepSeek、Anthropic、OpenAI、Gemini、Kimi、智谱、百炼、MiniMax、火山方舟、OpenRouter 的配置模板，也可以自己添加兼容的服务；**目前只有 DeepSeek 做过真实调用验证**，其他品牌请先小量试用。Celia 不提供也不转售模型额度。
- 你自己的邮箱账号（用于收发邮件）。

## 安装

下载 `Celia-版本号-arm64.dmg`，拖进「应用程序」。由于当前版本没有苹果公证，首次打开需要在系统设置里点一次「仍要打开」，步骤见 [安装说明](INSTALL.md)。下载后建议按 [校验说明](VERIFY.md) 核对文件指纹。

**Windows，或者想在浏览器里用：** 装[网页版](https://github.com/Scorpioxyb/celia/releases/tag/web-v0.0.9.35)（Mac 和 Windows 都有）。它同样在你自己的电脑上运行，资料和桌面版分开，从空资料开始，见[网页版说明](guide/11-web.md)。

## 当前状态与边界

- 当前版本见 [发布页](../../releases/latest)，**早期版本**。桌面版仅支持 macOS（Apple 芯片）；网页版支持 Apple 芯片的 Mac 和 64 位 Windows。
- 功能已用示例数据和自动化测试验证；**真实邮箱收发、除 DeepSeek 以外的模型服务、LinkedIn 功能尚未在大量真实使用中验证**，请先用不重要的数据和小量邮件试用，并定期备份 `~/.celia`。
- 未经苹果公证，因此首次打开需要手动允许。
- 领英相关功能使用你自己的专用浏览器资料，助手可以直接发私信；自动化访问可能触及领英的使用条款，**由你自行承担账号风险**，详见 [FAQ](FAQ.md)。
- 本项目是个人开发的工具，按「现状」提供，见 [使用条款](TERMS.md)。

## 第三方组件

Celia 使用了大量开源组件，许可证与致谢随每个发行版附带（`NOTICE.md`、`LGPL-REPLACEMENT.md` 和对应源码包）。

<sub>English: Celia is a macOS (Apple silicon) desktop workspace for manufacturing export sales — customer development, follow-up sequences, inquiries and quotes, with an AI assistant that researches buyers and their contacts, prepares outreach in the customer's language and sends when you say so; every action is logged and can be undone, and you can pause it at any time. Your data stays on your Mac; model calls go to the model service you choose. Download the DMG from Releases.</sub>
