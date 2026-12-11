# 留痕（Liúhèn）官网

留痕是一款本地优先的 Android 职场证据成长助手——每天 5 分钟记录一件真实小事，本地追问补全细节，沉淀为可检索的成长图谱，按需生成简历要点、周报与面试追问卡。

- **在线官网**：<https://liuheng.yankehu-ai.me/>
- **主应用仓库**：<https://github.com/greatleo31/daily-asking>

## 目录结构

- `_index.md` / `privacy.md` / `roadmap.md` / `feedback.md` / `404.md`：站点核心页面源文件
- `posts/`：更新手记文章（自动生成列表、Atom/RSS 订阅与 OG 封面图）
- `locales/`：中英文双语资源（`zh` / `en`）
- `_templates/` & `_static/`：Jinja 模板、样式与静态资源
- `build.py`：静态站点生成器（输出至 `_build/`，已忽略入库）

## 本地校验与构建

前置依赖：[Node.js](https://nodejs.org/)（校验翻译文件）与 [uv](https://docs.astral.sh/uv/)（运行构建脚本）。

```bash
# 1. 校验翻译完整性与占位符
node scripts/translations/validate.js

# 2. 构建静态站点到 _build/
uv run --script build.py build

# 3. 本地预览（可选）
uv run --script build.py serve
```

## 开源协议

本网站仓库基于 `earendil-works/website` 改建，遵循 [Apache-2.0](LICENSE) 协议；留痕主应用遵循 MIT 协议。
