# University Major Selector · Gaokao Decision Tool

> A browser-based tool for Chinese high school students — works with province-level data and has an optional AI advisor

**[中文说明 →](README.md)**

![Homepage](docs/screenshot-01-home.png)

---

Built on Ministry of Education public data (**2,756 universities · 860 undergraduate majors**), this static tool helps students and parents compare universities and majors without an account. The recommendation mode reads the files you select in your browser. It does not send them to a server. Mode 4 is optional and connects directly to the API endpoint you configure.

Styles are precompiled into `tailwind.css` (Tailwind CLI 3.x). After changing class names, run `scripts/build-css.sh` to regenerate the file. The page tries to load Google Fonts and falls back to system fonts when it cannot reach them.

---

## Five Modes

| Mode | Description |
|------|-------------|
| **01 Region → School → Major** | Filter universities by province/city/tier/type; view majors offered |
| **02 Major → School** | Pick a major, find all universities offering it nationwide |
| **03 Score-Based Recommendation** | Upload your province's admission data; get reach/match/safety recommendations (count adapts to your province's parallel-choice quota) |
| **04 AI University Advisor** | Configure an OpenAI-compatible endpoint that allows cross-origin requests from the site |
| **05 Provincial Rules** | Quick reference of all 31 provinces' exam modes (3+3 / 3+1+2 / traditional), voluntary modes, parallel-choice counts, and batches |

---

## Quick Start

Open the [GitHub Pages demo](https://shengdabai.github.io/College-Major-Selector/). The interface is in Chinese. Select “03 录取数据 · 分数 · 推荐” (admission data and score recommendations), then click “一键载入示例数据体验” (load demo data). The app fills in 600 and shows recommendations using a [synthetic dataset](data/demo-admission-2025.json), not real admission scores. No upload, account, or AI key is required.

To try the same steps locally:

```bash
git clone https://github.com/shengdabai/College-Major-Selector.git
cd College-Major-Selector
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/> in your browser. Stop the local server with Ctrl+C when done. Opening `index.html` directly may prevent the browser from fetching the bundled JSON.

---

## Mode 2: Major → School

![Major Filter](docs/screenshot-02-major.png)

Three-level drill-down: discipline category → subject group → specific major. Filter results by province, university tier, and whether it's a featured/key program.

---

## Mode 3: Upload Province Data · Score Recommendations

![Score Upload](docs/screenshot-03-score.png)

### Data You Need

- Historical **enrollment plans** (school, major, seats, tuition, subject requirements)
- Historical **major admission scores** (minimum score, minimum rank)
- Historical **school admission scores** (minimum score, minimum rank)
- Historical **rank tables** (score → cumulative count)

Source: your province's official college entrance exam website (all public data)

### JSON Format

File name must contain a 4-digit year (e.g. `2024.json`):

```json
{
  "plans": [...],
  "majorScores": [...],
  "schoolScores": [...],
  "rankTable": [{ "score": 680, "cum": 120 }],
  "_meta": { "province": "YourProvince", "year": 2024, "subject": "Physics" }
}
```

Scores and ranks are interpreted using the latest loaded year. Selecting a reference year changes the admission data used for matching.

For multiple years, `_meta.province` and `_meta.subject` must both be non-empty strings and match exactly after trimming whitespace. Single-year data without these fields remains usable, but cannot be combined with another year. If supplied, `_meta.year` must match the filename year. Clear loaded data before switching cohorts.

Demo data runs separately. Use “返回已上传数据” to restore uploaded data, or upload a valid file to return to it. Enter your score/rank again when returning. Clearing data removes both the demo and the saved upload session. Values outside the uploaded rank table's coverage are rejected instead of being clamped to its last row.

No coding needed: click "**Download JSON template/sample**" in Mode 3 and fill in a few rows by hand. Or install `openpyxl` and use the [conversion script](scripts/build_admission_json.py) after adapting its column mapping to your Excel headers. Multiple year files can be uploaded at once.

---

## Mode 4: AI University Advisor

![AI Advisor](docs/screenshot-04-advisor.png)

Choose a provider preset or enter an OpenAI-compatible API base URL. The endpoint must allow cross-origin browser requests and use HTTPS unless it is on loopback. Verify the endpoint before entering a key. When you have a key, clicking “保存配置并连接” (save and connect) with no conversation can send an opening request. So can page initialization with a saved key or clearing the conversation while a key is set. These requests may incur charges.

| Provider | API Base URL | Recommended Model |
|----------|-------------|-------------------|
| OpenAI (ChatGPT) | `https://api.openai.com/v1` | `gpt-4o` |
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` |
| Alibaba Qwen | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-max` |
| Moonshot · Kimi | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` |
| Zhipu · GLM | `https://open.bigmodel.cn/api/paas/v4` | `glm-4-plus` |
| Volcengine · Doubao | `https://ark.cn-beijing.volces.com/api/v3` | `doubao-pro-32k` |
| Baidu · ERNIE | `https://qianfan.baidubce.com/v2` | `ernie-4.5-turbo-8k` |
| Tencent Hunyuan | `https://api.hunyuan.cloud.tencent.com/v1` | `hunyuan-turbo` |
| MiniMax | `https://api.minimax.chat/v1` | `abab6.5s-chat` |
| SiliconFlow (aggregator) | `https://api.siliconflow.cn/v1` | `deepseek-ai/DeepSeek-V3` |
| Any self-hosted/proxy | your proxy URL | model name |

> Provider base URLs/model names may change over time — refer to each provider's official docs.

- The browser sends your API key in the `Authorization` header to the configured endpoint. The body contains the built-in system prompt and, when you chat, the conversation. Mode 3 files, scores, and ranks are not automatically added to these requests. Do not paste personal student information into the chat.
- The app saves the key, endpoint, and model in browser `localStorage` when available, or keeps them in page memory otherwise. The key mask does not encrypt the saved data. Chat history stays in page memory, but sent messages reach the configured endpoint. Clearing the chat does not remove a saved key. To remove the saved configuration, clear the site's browser data and reopen the page.

---

## Mode 5: Provincial Voluntary Rules

A quick reference for all 31 provinces: exam mode (3+3 / 3+1+2 / traditional), voluntary mode (college-major-group vs. major+college), undergraduate parallel-choice counts, batch setup, and each province's official exam-authority link. Pick your province to learn its rules, then upload your data in Mode 3 — recommendations are sized to your province's parallel-choice quota.

> Rules data (`data/province_rules.json`) is compiled from public sources for reference only; always defer to your provincial education examination authority's official announcement for the current year.

---

## Project Structure

```
.
├── index.html              # Single-page app
├── app.js                  # All interaction logic
├── data/
│   ├── universities.json   # 2,756 universities
│   ├── majors.json         # 860 undergraduate majors
│   └── province_rules.json # Voluntary rules for all 31 provinces
├── scripts/
│   ├── build_admission_json.py    # Generic Excel→JSON template (adapt column mapping)
│   ├── parse_data.py              # University/major public-data parser
│   └── build_relations.py         # School-major relations (heuristic)
└── docs/
    └── screenshot-*.png    # UI screenshots
```

---

## Local Checks

No dependencies or AI service calls are required:

```bash
node --test tests/admission.test.cjs
node --check app.js
node --check tailwind.config.cjs
bash -n scripts/build-css.sh
```

Tests use synthetic fixtures and mocked browser storage. Layout and full browser interactions require separate checks.

## Data Sources

- Ministry of Education: *National List of Regular Higher Education Institutions* (2021)
- *Catalog of Undergraduate Majors in Regular Higher Education Institutions* (2026)
- Official lists of 985 / 211 / Double First-Class universities
- Admission data: uploaded by the user — **no province-specific data is bundled with this project**

## Disclaimer

- "Majors offered" and "featured programs" are heuristic inferences based on school type, not official data
- Score recommendations are based on historical rank percentiles and are for reference only
- Always consult your school's official enrollment prospectus and your province's education examination authority

---

## License

[MIT](LICENSE) — free to use, PRs and issues welcome.
