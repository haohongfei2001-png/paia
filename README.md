> **Atelier V13 homepage:** coherent product outcomes and subordinate everyday details. See [website/atelier/PRODUCT_WORLD_V13.md](website/atelier/PRODUCT_WORLD_V13.md). Product example and interior routes retain V12.

> **Atelier V12:** current homepage, example, and shared interior finish. See [website/atelier/POLISH_V12.md](website/atelier/POLISH_V12.md). Historical notes below retain their original scope.

> **Atelier V11 · 2026-10-23.** Refines the accepted V10 presentation and replaces the obsolete public demo with the current product model. See [refinement notes](website/atelier/REFINEMENT_V11.md). Extension and services are unchanged.

> **23 October 2026 — Atelier V10 visual narrative.** The current homepage
> presents the archive, Thought Library, reuse and daily value through finite
> visual sequences. Approved Context/brand/privacy artwork is retained. See
> [website/atelier/README.md](website/atelier/README.md) and the scoped V10 receipt.
> The independent demo, interior routes and product runtime keep their owners.

> **23 October 2026 — Atelier V9 homepage.** The owner requested the current
> conversation design be published, with an independent hero background and a
> less rigid Thought Library presentation. The paired home templates and their
> scoped verification now live in [website/atelier/README.md](website/atelier/README.md).
> Other pages, the standalone demo, product runtime and release boundaries remain.

# PAIA — Personal AI Input Archive

**PAIA** is a local-first personal AI information and context system. It collects what users tell AI, preserves source evidence, and helps them turn their accumulated inputs into context they can edit, choose and reuse. A good reading experience supports this loop; PAIA is not positioned as a reading app.

This repository is the **authoritative development source for PAIA**. It contains the public product website, its browser-local interactive example, and the current Chrome Extension under `extension/`. Remote `main` and canonical product documents are the source of truth; local copies are working/runtime copies.

The repository does not contain real user archives, browser profiles, session credentials or private archive exports.

## Product website

https://inputarchive.com/

The v4 website implements the owner-selected visual direction, including a text-led opening followed by scroll-progressive input collection. English is the root language; `/zh/` contains complete paired Chinese pages and `/en/` preserves legacy English aliases.

Home, how-it-works, use cases, the interactive example, story, articles, practical data boundaries, private-beta application and legal/status pages form one site. Examples are fictional browser-local simulations, not live extension or AI connections. Source/provider availability is explicitly scoped to the current beta.

Website authority and maintenance:
- `WEBSITE_DESIGN.md` — current selected implementation direction, superseding rejected historical artboards.
- `website/README.md` — build, interaction, localization, verification and PDF instructions.
- `website/build.py`, `website/home.py`, `website/pages.py` — shared shell and bilingual page source.
- `assets/website/site.css`, `site.js`, `demo.js` — active production styles and behavior.
- Root HTML and paired `zh/` / `en/` HTML — generated production outputs.
- `website/export_pdf.py` and `website/pdf-requirements.txt` — actual-browser full-site PDF export and motion keyframes.
- `website/receipts/WEBSITE_V4.md` — implementation evidence and explicit limits.
- `extension/` — authoritative extension source, tests and canonical engineering documents.

Old root CSS/JS and `assets/screenshots/` are not the active v4 website. Do not edit them to change the current site. Website verification does not certify extension behavior.

## Development source of truth

The initial extension import was based on local source commit `063ddb5cfae3a8b1ec637c2604639cbde11529c7`, tagged `checkpoint-v0.11.1-thought-library-reading-closure`. That is the migration baseline only.

From the 2026-09-11 migration onward, development converges into remote `main`. Re-read current canonical status and active PR/head before work. Keep one writer per affected boundary; website changes must not rewrite an active extension writer's runtime, STATUS or receipts.

The initial migration excluded nested Git objects, QA browser profiles, local scratch work, generated release copies and large historical build outputs. See `extension/SOURCE_SNAPSHOT.md` for the migration record.

## Data boundaries

The website does not connect to visitors' PAIA archives and includes no analytics or behavioral tracking scripts. Its interactive example uses fictional data in browser memory. The private-beta form is the exception: data the visitor explicitly submits is forwarded through the existing FormSubmit action to the project contact email, with explicit consent.

Extension privacy and security boundaries are documented in `extension/PRIVACY.md`, `extension/PRODUCT_SPEC.md` and canonical Consumer Product v1 documents. Website styling and examples do not enlarge capture, AI-processing, synchronization or context-sharing permissions.

## Product status

PAIA is in active development and private beta. Product structures and optional AI capabilities may evolve. Current capability and certification statements must come from current canonical documents, not old screenshots or marketing examples.

## 知识产权声明 | Intellectual Property Notice

**Copyright © 2026 Hongfei Hao. All Rights Reserved.**

本仓库公开用于作品展示、技术交流与学术研究，未采用开源许可证。公开展示不授予额外的使用权。

作者依法保留对其原创源代码、界面设计、视觉资产、交互设计的具体表达、技术文档及其他原创成果的全部相关权利。

除法律另有规定、GitHub 服务条款允许或已有有效授权外，未经作者事先书面许可，任何个人、团队、组织或企业，无论规模大小、是否营利，均不得：

- 复制、修改、移植、分发或重新包装上述受保护的成果。
- 通过人工或人工智能等方式，对上述成果进行实质性复制或复刻。
- 将上述成果全部或部分整合到其他产品、服务或商业项目中。
- 通过更换品牌、修改外观或重构代码等方式掩盖未经授权的复制和使用。

第三方内容的权利归原权利人所有，适用其各自的许可条款。作者欢迎交流与授权合作，并保留依法追究侵权责任的权利。

*我愿意公开自己的创造，也希望每一位创造者都能尊重他人为原创所付出的时间、思考与劳动。*

<details>
<summary>English · Public repository, no open-source license</summary>

This repository is public for demonstration, technical discussion and academic research. Publication grants no additional rights. Hongfei Hao reserves all rights to his original source code, interface designs, visual assets, creative expression of interactive features, technical documentation and other protected works.

Except as permitted by law, the GitHub Terms of Service or an existing valid license, individuals and organizations of any size, whether commercial or nonprofit, need the author’s prior written permission to copy, modify, port, distribute, repackage or substantially reproduce this work, including with AI tools, or to incorporate any part of it into another product, service or commercial project. Rebranding, visual changes or code refactoring do not excuse unauthorized copying or use.

Third-party materials remain subject to their respective licenses. The author welcomes inquiries about licensing and collaboration and reserves the right to pursue legal remedies for infringement.

</details>
