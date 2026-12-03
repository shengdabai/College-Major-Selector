<div align="center">

# 🎓 智慧大学 · 高考志愿决策参考工具

**上传本省录取数据，在浏览器内生成「冲 / 稳 / 保」参考表。无需注册。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![纯静态](https://img.shields.io/badge/架构-纯静态_·_零后端-orange.svg?style=flat-square)](index.html)
[![隐私](https://img.shields.io/badge/隐私-数据本地处理-success.svg?style=flat-square)](#-隐私与数据如何流动)
[![全国通用](https://img.shields.io/badge/覆盖-全国_31_省-c8102e.svg?style=flat-square)](data/province_rules.json)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](#-参与贡献)

### [▶ 在线免登录体验 (GitHub Pages)](https://shengdabai.github.io/College-Major-Selector/)

> 不用上传个人资料或配置 AI，可先用合成数据体验。

[English README →](README_EN.md)

![首页](docs/screenshot-01-home.png)

</div>

---

基于教育部公开数据（**2,756 所院校 · 860 个本科专业**），面向高三学生与家长的志愿决策**参考**工具。上传本省历年录取数据即可生成冲 / 稳 / 保推荐，内置全国 31 省志愿填报规则，并提供可选的 AI 顾问。**志愿匹配在浏览器内完成。AI 顾问会直连你配置的接口。**

## ✨ 为什么用它

| | |
|---|---|
| 🗺️ **全国通用** | 不绑定任何省份，上传本省数据即用，内置 31 省志愿规则 |
| 🔒 **隐私本地化** | 录取数据 / 成绩 / 位次在浏览器本地解析，不上传服务器 |
| 🚀 **零注册 · 免安装** | 打开网页即用，无需账号；纯静态、可自行部署到任意静态托管 |
| 🤖 **可选 AI 顾问** | 可配置支持浏览器跨域请求的 OpenAI 兼容接口 |
| 📊 **冲稳保推荐** | 按位次比例匹配，推荐数量按本省平行志愿数自适应 |
| 📖 **数据公开可查** | 院校 / 专业来自教育部公开名单，规则附各省考试院来源 |

---

## 🚀 快速开始

**方式一：在线体验（零安装，推荐）**

打开 [GitHub Pages 在线版](https://shengdabai.github.io/College-Major-Selector/)。选择「03 录取数据 · 分数 · 推荐」，点「一键载入示例数据体验」。页面会填入示例分数 600 并生成推荐。示例使用[合成录取数据](data/demo-admission-2025.json)，不代表任何省份的真实录取结果，不需要 AI Key。

**方式二：本地运行**

```bash
git clone https://github.com/shengdabai/College-Major-Selector.git
cd College-Major-Selector
python3 -m http.server 8000 --bind 127.0.0.1
```

浏览器打开 <http://127.0.0.1:8000/>，按同样的步骤加载示例。完成后按 Ctrl+C 停止服务。不要双击 `index.html` 试用，浏览器可能拦截本地文件中的 `fetch` 请求。

---

## 🧭 五种使用模式

| 模式 | 你能做什么 |
|------|-----------|
| **01 地域 → 学校 → 专业** | 按省份 / 城市 / 等级 / 类型筛选院校，展开看开设专业与优势专业 |
| **02 专业 → 地域 → 学校** | 选定专业反查全国开设院校，按省份 / 等级 / 优势二次筛选 |
| **03 录取数据 · 分数推荐** | 上传本省录取 JSON（或一键载入示例），按位次生成冲 / 稳 / 保三档推荐，数量按本省平行志愿数自适应 |
| **04 大学专业顾问** | 配置支持跨域的 OpenAI 兼容接口，使用内置系统提示词 |
| **05 各省志愿规则** | 全国 31 省高考模式（3+3 / 3+1+2 / 文理）、志愿模式、平行志愿数、批次速查 |

<table>
<tr>
<td width="50%"><img src="docs/screenshot-03-score.png" alt="分数推荐"><br><div align="center"><sub>模式三 · 冲稳保推荐</sub></div></td>
<td width="50%"><img src="docs/screenshot-04-advisor.png" alt="AI 顾问"><br><div align="center"><sub>模式四 · AI 大学专业顾问</sub></div></td>
</tr>
</table>

---

## 🔐 隐私与数据如何流动

- **模式三**在浏览器内存中解析你选的录取 JSON 并计算推荐，不会自动把该文件、成绩或位次发给 AI 顾问。页面仍会请求站点静态资源（含公开数据和合成样例），也会尝试加载 Google Fonts。
- **模式四**将 API Key、接口地址和模型保存到浏览器的 `localStorage`（存储不可用时只保留在当前页面内存），对话只放在当前页面内存。输入框的掩码不代表加密。不要在共用浏览器中保存 Key。
- 顾问直接向你配置的接口发送请求，API Key 在 `Authorization` 请求头里，系统提示词和发送时的对话在请求正文里。保存配置时若没有对话、有已保存 Key 时页面初始化，以及有 Key 时点「清空对话记录」，均可自动发送开场请求。开场请求也会携带 Key 和系统提示词，可能产生费用。
- 以你配置的服务商或代理为准。接口需支持浏览器跨域请求，非本机地址须使用 HTTPS。未核实的代理不要填入 Key，不要把考生个人信息粘贴进对话。清空对话不会清除已保存的 Key。要删除保存的配置，请清除该站点的浏览器数据并重新打开页面。

---

## 📥 准备本省数据（模式三）

### 小白三步法

1. **先体验**：点模式三「一键载入示例数据体验」，或下载 JSON 模板/示例看格式。
2. **填数据**：从本省教育考试院 / 阳光高考平台获取公开的招生计划、专业录取分、一分一段表，照模板填进 JSON（文件名含 4 位年份，如 `2025.json`）。
3. **上传使用**：把 JSON 拖进上传区，分数推荐、院校趋势、招生计划三个子功能自动启用。

<details>
<summary>开发者：用脚本批量把 Excel 转成 JSON</summary>

```bash
# 先安装 openpyxl，再按本省 Excel 表头调整脚本内的 COLUMN_MAP
python3 scripts/build_admission_json.py "你的Excel.xlsx" 2025 --province 河南 --subject 物理类
# 生成 data/2025.json，再到网页上传
```
JSON 字段契约见[转换脚本](scripts/build_admission_json.py)顶部注释。

输入分数和位次按当前已载入的最新年份解释；选择参考年份只改变匹配的录取数据。

多年份文件的 `_meta.province`（省份）和 `_meta.subject`（科类）必须填写完整且完全一致；首尾空格会被去掉。缺少这些字段的单年文件仍可使用，但不能与其他年份合并。`_meta.year` 如有填写，必须与文件名年份一致。若要切换省份或科类，请先清除已载入数据。

示例模式独立运行，不与已上传数据混算。体验后可点「返回已上传数据」，或上传有效文件以返回此前数据；返回时需重新输入分数或位次。「清除已载入数据」会同时清除示例与暂存的上传数据。分数或位次超出已上传一分一段表范围时，工具会停止换算，需先检查输入或补充数据。

</details>

---

## ❓ 常见问题

**Q：我的成绩和录取数据会被上传吗？**
模式三不会把上传的文件、成绩或位次发给服务器。如果你主动把这些信息写入模式四的对话，就会发给你配置的接口。

**Q：支持我们省吗？**
支持任意省份。工具不内置任何省份的录取数据，你上传本省公开数据即可；各省志愿规则（模式五）已覆盖全国 31 省。

**Q：为什么不直接内置各省录取数据？**
全国各省各科类录取数据每年数十万条，全内置会让网页体积巨大且很快过时。改为本地上传：秒开、可用最新数据、且不替你保管敏感数据。

**Q：AI 顾问的 API Key 安全吗？**
Key 会保存在当前站点的浏览器存储中，并随顾问请求发到你配置的接口。不要在不信任的站点、设备或代理上输入 Key。

**Q：推荐结果可以直接照着填志愿吗？**
不可以。本工具仅供**参考**，推荐基于历年位次比例。最终请以学校招生章程与本省教育考试院当年正式公告为准。

---

## 📂 项目结构

```
.
├── index.html                    # 单文件 SPA 主页面
├── app.js                        # 全部交互逻辑（纯前端）
├── data/
│   ├── universities.json         # 全国高校数据（2,756 所）
│   ├── majors.json               # 本科专业目录（860 个）
│   ├── province_rules.json       # 全国 31 省志愿填报规则
│   └── demo-admission-2025.json  # 合成示例数据（非真实，仅供体验）
├── scripts/build_admission_json.py  # Excel→JSON 通用转换模板
└── docs/screenshot-*.png         # 界面截图
```

---

## 本地验证

无需安装依赖，不调用 AI 服务：

```bash
node --test tests/admission.test.cjs
node --check app.js
node --check tailwind.config.cjs
bash -n scripts/build-css.sh
```

测试使用合成数据与模拟浏览器存储，覆盖录取数据校验、示例隔离、异步清除、CSV 导出及 URL 参数安全。浏览器中的布局和完整交互仍需另行检查。

## 🤝 参与贡献

欢迎提交 Issue 与 PR：补充 / 修正各省志愿规则、改进 UI、补充数据转换脚本等。
请先阅读 [SECURITY.md](SECURITY.md)，并确保不提交任何真实考生 / 个人隐私数据。

## 📜 数据来源与免责声明

- 教育部《全国普通高等学校名单》、《普通高等学校本科专业目录》、985/211/双一流官方名单
- 各省志愿规则：公开信息整理，附各省教育考试院来源，**以官方当年公告为准**
- 录取数据：由用户自行上传，**本项目不内置任何省份录取数据**
- 「开设专业 / 优势专业」为基于学校类型的启发式推断；分数推荐基于历年位次比例，仅供参考，**不构成志愿填报建议**

## License

[MIT](LICENSE) — 自由使用，欢迎 PR 与 Issue。
