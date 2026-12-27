# AI 设计与广告材料技能

> 设计总监、品牌物料、审美把关与广告材料选型

作者：[inspiration-smuggler](https://github.com/inspiration-smuggler)

一个融合 Skill：在真实生产中打磨出来的设计能力、视觉设计与品牌物料、审美与艺术指导、广告材料全品类四套方法，合并为一个可直接安装使用的技能。核心是根目录 `SKILL.md`，细节查表与词库在 `references/`（28 份）。可直接用于支持 Skill 的 Agent，也可把内容粘贴给任意大模型（Muse / 豆包 / Gemini 等）当工作手册用。

## 能干什么

- **当设计总监**：空间功能规划与效果图、平面设计（logo / 插画 / UI / 图文排版 / 字体）、海报与广告创意、文化墙、画册，含透视相机段模板、墙面尺度硬规则、印刷工艺约束与横切出图质量规范（300 DPI、文字两段式、逐字校对）。
- **批量生产品牌物料**：先定视觉规范与标准样张，再套模板批量出多渠道成套图，易变信息（价格/日期）与固定版式分离，逐张看图验收。
- **审美把关**：任何视觉产出开工先定审美简报（调性 / 配色令牌 / 材质 / 光效 / 入场编排）与三旋钮，交付前过俗气避坑清单与审美五问；用户说不好看/太素/俗气时逐项定位病因、改结构不只调参数。
- **广告材料选型**：板材、发光字、门头、灯光、喷绘贴膜的规格、颜色与 RAL 色值桥接、加工安装工艺与选型避坑，并配可直接拼进生图提示词的材料外观描述词与门头/室内效果图示例。色值只引用带来源的数值，查不到明说未核到，绝不编造。

## 模块表

| 模块 | 内容 | 主要 references |
|---|---|---|
| 一、设计能力 | 原创方向、空间规划/效果图/透视、logo 品牌、插画、UI、排版字体、海报广告、制作工艺、文化墙、画册、质量规范、评审自检 | `art-direction.md`、`space-planning.md`、`space-render.md`、`perspective.md`、`logo-brand.md`、`illustration.md`、`ui-design.md`、`layout-type.md`、`poster-ad.md`、`print-production.md`、`culture-wall.md`、`brochure-layout.md`、`quality-spec.md`、`review-checklists.md` |
| 二、视觉设计与品牌物料 | 视觉规范、标准样张、模板脚本批量生产、逐张看图验收清单与避坑 | 全部在 `SKILL.md` 模块二 |
| 三、审美与艺术指导 | 审美简报、三旋钮、六步流程、形态真实律、审美五问 | `color-systems.md`、`materials-textures.md`、`light-effects.md`、`entrance-choreography.md`、`composition-whitespace.md`、`anti-tacky-checklist.md`、`sources.md` |
| 四、广告材料 | 板材、发光字、门头与色值、灯光、喷绘贴膜与展示类、生图描述词库、长城板型材全规格 | `boards.md`、`channel-letters.md`、`storefront.md`、`lighting.md`、`print-films.md`、`image-prompts.md`、`changchengban-profiles.md` |

共同原则、完整使用流程与红线（数值不编造、字体版权、政治性符号、价格口径等）见 `SKILL.md`。

## 安装方法

1. 克隆本仓库：`git clone https://github.com/inspiration-smuggler/ai-design-advertising-skills.git`
2. 把仓库根目录（`SKILL.md` + `references/`）复制到你的 Agent 技能目录即可，技能名为 `ai-design-advertising-skills`；
3. 没有 Agent 的，把 `SKILL.md` 全文发给大模型并说明任务，需要细节时再附上对应 `references/` 文件，同样生效。

## 许可

本仓库采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)（知识共享 署名-非商业性使用 4.0 国际）许可，全文见 [LICENSE](LICENSE)。

- **可以**：下载、学习、个人使用；二次修改后署名分享（须注明作者 inspiration-smuggler 及原仓库链接，并说明所做修改）。
- **不可以商用**：不得将本仓库内容用于商业目的，包括但不限于付费上架、打包售卖、作为商业产品/服务的组成部分或为其引流获利。商用须事先取得作者书面授权。
- 个别方法论源自公开项目再原创重写，文内已标注来源与授权边界，请保留标注。

Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may download, study, use it for personal purposes, and share adaptations with attribution. **Commercial use is prohibited** — including paid listing, resale, or use in commercial products/services — without prior written permission from the author.

### 附加条款 / Additional Terms

以下条款是对 CC BY-NC 4.0 许可的补充说明，用于明确「非商业性使用」的范围与署名方式；如与许可正文有冲突，以许可正文为准。

1. **商用定义从宽**：任何直接或间接以营利为目的的使用均属商用、为本许可所禁止，包括但不限于：付费上架技能市场、打包或拆分售卖、作为付费产品/课程/服务的一部分、通过 SaaS 或托管服务调用、企业或组织内部用于商业项目、以及免费分发但靠广告/带货/返佣等方式引流变现。
2. **禁止换皮**：改名、翻译、改写、摘取部分内容后再分发，仍受本许可约束，不得以此绕过非商业限制。
3. **署名要求**：分享或改编须保留作者名 inspiration-smuggler 与原仓库链接 https://github.com/inspiration-smuggler/ai-design-advertising-skills ，标明所做改动，且不得暗示作者为其背书。
4. **权利保留**：作者保留全部权利，可自行商用本仓库内容并另行授权他人；本许可不授予任何商标权。
5. **商用授权**：商用须事先取得作者书面授权，请通过本仓库的 GitHub Issue 联系。
6. **违规终止**：违反本许可或上述条款，许可自动终止。
7. **免责**：本仓库内容按现状提供，不作任何明示或默示担保。

The following terms supplement the CC BY-NC 4.0 license by clarifying the scope of "NonCommercial" use and the manner of attribution; in case of conflict, the license text prevails.

1. **Broad definition of commercial use**: Any use directly or indirectly for commercial advantage or monetary compensation is prohibited, including but not limited to: paid listing on skill marketplaces, selling the work in whole or in part, incorporating it into paid products/courses/services, invoking it via SaaS or hosted services, internal use by a company or organization for commercial projects, and free distribution monetized through advertising, affiliate sales, or commissions.
2. **No circumvention by rebranding**: Renaming, translating, rewriting, or excerpting parts of the work for redistribution remains subject to this license and may not be used to evade the NonCommercial restriction.
3. **Attribution**: Sharing or adapting must credit the author inspiration-smuggler with a link to https://github.com/inspiration-smuggler/ai-design-advertising-skills , indicate changes made, and must not imply endorsement by the author.
4. **Rights reserved**: The author reserves all rights, including commercial use and separate licensing; no trademark rights are granted.
5. **Commercial licensing**: Commercial use requires prior written permission from the author; contact via a GitHub Issue in this repository.
6. **Termination**: Violation of the license or these terms automatically terminates your rights.
7. **Disclaimer**: The work is provided "as is", without warranty of any kind.

## 更新日志

- **2026-12-27**：许可变更 MIT → CC BY-NC 4.0（可下载使用、署名分享，禁止商用，商用须作者书面授权）。
