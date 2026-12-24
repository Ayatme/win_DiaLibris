<div align="center">
  <img src="promo/hero-banner.png" alt="DiaLibris · 新岁雅读" width="100%">
</div>

<h1 align="center">DiaLibris · Windows 电子书阅读器</h1>

<p align="center">
  <b>一卷在手，静享阅读。</b>原生 Qt 渲染的 Windows 桌面电子书阅读器 —— 新岁主题喜庆上新。
</p>

<p align="center">
  <a href="https://github.com/Ayatme/win_DiaLibris/releases/latest"><img src="https://img.shields.io/github/v/release/Ayatme/win_DiaLibris?include_prereleases&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=C8372D" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%2010%20%2F%2011%20x64-0B2F4C" alt="平台">
  <img src="https://img.shields.io/badge/%E7%95%8C%E9%9D%A2-Qt%206%20%E5%8E%9F%E7%94%9F%E6%B8%B2%E6%9F%93-C9A84C" alt="界面">
  <a href="https://amazesoft.xyz"><img src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-amazesoft.xyz-C8372D" alt="官网"></a>
</p>

> 本仓库仅用于发布 **DiaLibris Windows 版可下载程序、界面截图与宣传资料**，不包含源代码。

---

## 立即下载

| 版本 | 安装包（便携版，解压即用） | 大小 | SHA-256 |
| --- | --- | --- | --- |
| **1.1.0 内测版**（2026-12-24） | [DiaLibris-1.1.0-beta-20261223-win-x64-portable.zip](https://github.com/Ayatme/win_DiaLibris/releases/download/v1.1.0-beta-20261223/DiaLibris-1.1.0-beta-20261223-win-x64-portable.zip) | 约 406 MB | `bab3dd35bed0785a6e9d7cdc061ac163397c9162b88e4fdbaa3ddf874e546d3b` |

**使用方法**：下载 zip → 解压到任意目录 → 双击 `DiaLibris.exe` 即可，无需安装。压缩包内附《内测说明》。

- 系统要求：Windows 10 / 11 x64
- 阅读、书单、笔记、朗读等基础功能**无需登录**即可使用
- 内测版解锁 Pro 与全部主题需要**内测资格码**（见下方「内测资格码与 Pro」）

---

## 新岁主题 · 界面一览

朱砂红侧栏、暖象牙纸面、描金点缀 —— 「新岁」限定主题陪你红笺金字读好书。

<table>
  <tr>
    <td width="50%"><img src="screenshots/01-bookshelf.png" alt="书架"></td>
    <td width="50%"><img src="screenshots/02-reader.png" alt="沉浸阅读"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>我的书架</b> · 封面 / 进度 / 最近阅读一目了然</sub></td>
    <td align="center"><sub><b>沉浸阅读</b> · 双页排版、宋楷字体、插图与章节进度</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/03-tts.png" alt="听书朗读"></td>
    <td><img src="screenshots/04-translate.png" alt="双语翻译"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>听书朗读</b> · 玻璃磨砂悬浮工具栏，朗读段落实时高亮</sub></td>
    <td align="center"><sub><b>双语翻译</b> · 原文 / 译文 / 对照三视图，逐段同步</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/05-annotation.png" alt="批注浮层"></td>
    <td><img src="screenshots/06-lists.png" alt="官方书单"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>批注与浮层</b> · 双页模式悬停批注文字，浮层就近展开</sub></td>
    <td align="center"><sub><b>书单中心</b> · 31 份官方编辑精选书单与专题策展</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/07-notes.png" alt="全部笔记"></td>
    <td><img src="screenshots/08-settings.png" alt="偏好设置"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>全部笔记</b> · 书签、批注、高亮、勘误便签墙，一键导出</sub></td>
    <td align="center"><sub><b>偏好设置</b> · 日间 / 纸张 / 暗夜 / 圣诞 / 新岁主题随心切换</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/09-dict.png" alt="离线词典与翻译语言包"></td>
    <td><img src="screenshots/10-login.png" alt="华为帐号登录"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>离线词典</b> · 推荐词典一键下载安装，离线翻译模型可选</sub></td>
    <td align="center"><sub><b>华为帐号登录</b> · 系统浏览器授权，仅用于权益兑换与恢复</sub></td>
  </tr>
</table>

---

## 功能亮点

**📚 书架与导入**
- 支持导入 EPUB、TXT、PDF、DOCX、DOC、HTML、MOBI、AZW3 八种格式，预载 17 本公版经典
- 书籍指纹采用 BLAKE3-256 流式校验，自动生成缺失封面，支持批量管理、列表 / 网格视图与搜索筛选

**📖 阅读体验**
- 上下滚动、左右滑动、仿真翻页三种翻页方式；单页 / 双页自由切换
- 宋体（衬线）、楷体等正文字体与典藏书刊排版风格，字号、行距、页边距精细可调
- 多套主题：日间、纸张、暗夜，以及免费的季节限定 **圣诞** 与 **新岁** 主题
- 沉浸全屏、目录、全文搜索、阅读进度显示

**🎧 听书朗读**
- 玻璃磨砂悬浮工具栏：播放 / 暂停、上一段 / 下一段、语速、音量与音色选择
- 当前朗读段落在正文中实时高亮；基础音色免费，Kokoro 等高级音色属于 Pro 权益

**🌐 双语翻译**
- 英文 → 中文逐段翻译，原文 / 译文 / 对照三视图同屏阅读
- 离线翻译模型可选：OPUS-MT 英中（约 110 MB）、混元 Hy-MT3（约 1.3 GB）、多语种 M2M100（约 614 MB）
- Pro 解锁：一键全书翻译、批量章节翻译、自动预翻译、高级双语排版、术语词典、EPUB 导出

**✍️ 批注与笔记**
- 划选高亮、批注、勘误、书签；单页右侧批注卡片，双页悬停浮层
- 「全部笔记」便签墙按书归档，支持搜索、筛选与导出 Markdown，可「回到原文」定位

**📑 书单与词典**
- 我的书单 + 31 份官方编辑精选书单与专题策展
- 离线 StarDict 词典：支持 `.ifo` 本地导入；内置推荐词典一键下载安装（FreeDict 英汉 19,345 词、StarDict 英汉 51,214 词、CEDICT 汉英 31,992 词）

**🔒 本地优先**
- 所有书籍、进度、笔记均保存在本机 `%APPDATA%\com.dialibris.app`，绝不上传云端
- 绝不写入、移动或删除用户原始电子书；DRM 加密文件会明确提示不支持

---

## 宣传海报

<p align="center">
  <img src="promo/feature-poster.png" alt="DiaLibris 功能海报" width="420">
  &nbsp;&nbsp;
  <img src="promo/social-square.png" alt="DiaLibris 新岁雅读分享卡" width="420">
</p>

<p align="center"><sub>左：六大功能一览海报 · 右：新岁雅读分享方图</sub></p>

---

## 免费版 vs Pro 版

免费版**永久可用、无广告**，阅读器的基本能力全部免费；DiaLibris Pro 面向翻译效率与高级使用需求，两者差别如下：

| 权益 / 功能 | 免费版（永久可用） | DiaLibris Pro |
| --- | --- | --- |
| 导入格式 | 八种格式：EPUB / TXT / PDF / DOCX / DOC / HTML / MOBI / AZW3 | 同免费版 |
| 书籍数量 | 不限 | 不限 |
| 书架管理、阅读排版、翻页模式、目录与全文搜索 | ✅ 全部可用 | 同免费版 |
| 书签 / 高亮 / 批注 / 勘误 / 全部笔记与导出 | ✅ 全部可用 | 同免费版 |
| 书单中心（我的书单 + 官方书单） | ✅ 可用 | 同免费版 |
| 离线词典（StarDict 导入 + 推荐词典一键安装） | ✅ 可用 | 同免费版 |
| 离线翻译模型下载（OPUS-MT / 混元 / M2M100） | ✅ 免费下载使用 | 同免费版 |
| 听书朗读 | 系统朗读 + 基础音色（MeloTTS），不限时长、基础语速调节 | 解锁**高级朗读音色**（Kokoro 等） |
| 单章翻译（英 → 中） | 单章翻译不限次数；单次最长约 1 万汉字或 5 千英文单词，超长章节按阅读单元逐段翻译 | 整章一次完成，不受分段限制 |
| 整本书翻译 | ❌ 需逐章手动翻译 | ✅ **一键翻译整本书** |
| 批量章节翻译 | ❌ | ✅ 勾选多个章节排队翻译，自动跳过已完成章节 |
| 自动预翻译 | ❌ | ✅ 阅读新章节时后台自动预翻译后续 1~2 章 |
| 双语对照排版 | 基础双语对照视图（原文 / 译文 / 对照三视图） | ✅ **高级双语排版**：原文与译文独立字号、颜色、间距与上下顺序，自定义双语设置 |
| 术语词典 | ❌ | ✅ 统一人名、地名与专有名词译法 |
| 翻译任务管理 | ❌ | ✅ 查看任务进度，暂停 / 继续 / 删除任务，一键续跑 |
| 译文导出 | ❌ | ✅ 导出纯译文或双语对照 **EPUB** |
| 广告 | 无广告 | 无广告 |
| 获取方式 | 免费使用 | 内测期凭**内测资格码**兑换，一次解锁、永久有效（非订阅、不自动续费；Windows 与 HarmonyOS 权益独立） |

**阅读主题（独立权益，不含在 Pro 内）**：免费版含「纸白 / 暖黄 / 暗夜」3 套阅读主题，另有 12 套付费阅读主题（青瓷、羊皮纸、墨蓝、松林、暮紫、沙丘、宋韵、浮世绘、苔庭、书斋、盛唐、月份牌），每套均可免费试用 5 分钟；「全部主题解锁」为独立权益，Pro 不自动解锁主题。内测资格码可一次同时解锁 **DiaLibris Pro** 与 **全部主题解锁** 两项永久权益。界面主题（日间 / 纸张 / 暗夜 / 圣诞 / 新岁）全部免费。

---

## 内测资格码与 Pro

DiaLibris 采用 **免费基础版 + DiaLibris Pro + 全部主题解锁** 的权益模式，两项权益相互独立：

| 权益 | 内容 |
| --- | --- |
| **DiaLibris Pro** | 一键全书翻译、批量章节翻译、自动预翻译、高级双语排版、术语词典、高级任务管理、EPUB 导出 |
| **全部主题解锁** | 解锁全部付费阅读主题（另有 5 分钟免费试用） |

**如何解锁**：
1. 打开「设置 → 账号与权益」，点击「使用华为帐号登录」，在系统浏览器中完成华为帐号授权（首次登录自动创建账号）；
2. 在「账号与权益」页点击「兑换资格码」，输入 `DR-FR-XXXX-XXXX-XXXX` 格式的内测资格码；
3. 兑换成功后，Pro 与全部主题立即生效，重启或断网后仍可使用（权益快照由服务端签名、本机验签并离线缓存）。

**内测资格码获取方式**：请联系QQ3968034771领取，或关注官网 [amazesoft.xyz](https://amazesoft.xyz) 发布的领取方式。资格码数量有限，先到先得。

**规则说明**：
- 每个资格码只能兑换一次，**一码一机**：兑换后同时绑定兑换者的华为帐号与当前这台电脑；
- 同一华为帐号换到另一台电脑无法使用该权益；换机或重装系统后请联系作者解绑，再用同一账号在新设备重新兑换同一张码；
- Windows 与 HarmonyOS 的权益相互独立，不跨平台共享；
- 内测阶段不开放应用内购买，也不提供订阅或自动续费；资格码仅供内测体验，请勿转发他人。

---

## 即将推出：DiaLibris 鸿蒙版

<p align="center">
  <img src="promo/harmonyos-teaser.png" alt="DiaLibris 鸿蒙版即将推出" width="100%">
</p>

**DiaLibris 鸿蒙版** 正在筹备中，即将登陆 HarmonyOS NEXT —— 下图为鸿蒙版**书架界面实机截图**：
- 与 Windows 版同源的原生排版与主题体系
- 书架、书单、笔记、我的四大板块一屏直达，掌上书房随手翻开
- 所有内容保存在本机，鸿蒙端权益独立，正式发布信息将通过官网第一时间公布

<table>
  <tr>
    <td width="240" valign="top"><img src="screenshots/harmonyos-bookshelf.png" alt="DiaLibris 鸿蒙版书架界面（实机截图）" width="240"></td>
    <td valign="top">
      <b>鸿蒙版 · 书架界面实机截图</b><br><br>
      · 顶部「继续阅读」卡片：最近阅读的书、阅读进度与「继续」按钮一目了然<br>
      · 书架三列网格，封面标注 EPUB / HTML 等格式，支持搜索、排序与编辑书架<br>
      · 底部导航：书架 · 书单 · 笔记 · 我的<br>
      · 所有内容均保存在本机，不上传云端
    </td>
  </tr>
</table>

敬请关注官网 **[amazesoft.xyz](https://amazesoft.xyz)**，第一时间获取鸿蒙版上线消息与内测机会。

---

## 关于惊叹软件 AmazeSoft

DiaLibris 由 **惊叹软件（AmazeSoft）** 出品。惊叹软件是一个坚持「本地优先、离线可用」的独立软件品牌，旗下还有加密日记 DiaMemo、鱼小译批量翻译等工具。

- 🌐 官网：[https://amazesoft.xyz](https://amazesoft.xyz)
- 📦 版本发布：[GitHub Releases](https://github.com/Ayatme/win_DiaLibris/releases)
- 💬 问题反馈：欢迎在 [Issues](https://github.com/Ayatme/win_DiaLibris/issues) 留言

---

## 更新日志

### 1.1.0 内测版 · 新岁雅读（2026-12-24）
- 新增「新岁」喜庆主题与「圣诞」季节限定主题
- 账号体系升级为华为帐号服务（Account Kit，系统浏览器 OAuth 授权）
- 内测资格码支持一码一机设备绑定：一次性兑换，同时绑定华为帐号与当前设备
- 权益快照服务端签名 + 客户端本地验签，离线缓存断网可用
- 优化批注卡片与双页浮层的留白与阅读舒适度
- 新增离线词典推荐一键下载安装、查词空结果引导
- 朗读工具栏按玻璃磨砂悬浮规范重绘，当前朗读段落实时高亮

### 1.0.0（2026-12）
- 首个正式版本：书架管理、多格式导入、阅读排版、主题、朗读、翻译、批注笔记、书单中心

---

## 声明

- 本仓库仅提供 **README、界面截图、宣传图片** 以及通过 Releases 发布的 **可执行程序**，不包含任何源代码。
- 程序为闭源软件，内测版部分高级功能需使用内测资格码解锁。
- 请从本仓库 Releases 或官网下载程序；从其他渠道获取的安装包可能被篡改，请核对上方 SHA-256。
