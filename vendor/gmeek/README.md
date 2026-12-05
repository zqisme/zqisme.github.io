# vendor/gmeek

上游：[Meekdai/Gmeek](https://github.com/Meekdai/Gmeek) **v2.25**（MIT，见 `LICENSE`）。

## 为什么放在仓库里

上游自 2026-02-05 后基本停更，最新 tag 仍是 v2.25。原来每次 Actions 都 `git clone` 上游再 `pip install`，既受 GitHub/PyPI 网络抖动影响，也无法控制依赖版本。现在把 `Gmeek.py` 与依赖清单固化进仓库，workflow 不再联网拉上游源码。

## 本地补丁（与上游 v2.25 的差异）

只改了 `Gmeek.py` 的 `markdown2html()`：

- **正文 Hash 缓存**：`sha256(RENDER_CACHE_VERSION + 正文)` 命中 `.gmeek-cache/markdown/<hash>.html` 时直接复用渲染结果，不再调用 GitHub Markdown API。改 `site.css` / 模板触发全量重建时，未改正文的文章为 0 次 API 调用。
- **重试**：`POST /markdown` 失败（429/5xx，或 403 且 `X-RateLimit-Remaining: 0`）最多重试 3 次，指数退避并尊重 `Retry-After`；仍失败则明确报错，不会静默写空文章。
- 新增常量 `RENDER_CACHE_VERSION`；GitHub 渲染行为或补丁变化时递增，使旧缓存自动失效。

## 升级方式

上游已停更，默认不升级。若将来要升级：对比上游 `Gmeek.py` 与 `requirements.txt`，手工移植本文件的 `markdown2html()` 补丁，并在改动后把所有 23 篇的 HTML 与线上旧版本做 diff。**不要自动覆盖本文件。**

## 缓存清理

`.gmeek-cache/markdown/` 会随构建提交。想强制重渲染时删掉该目录后再跑一次构建即可。
