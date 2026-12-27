# 能力边界 (Capabilities & Boundaries)

> 本文件由 `SKILL.md` 引用，集中定义 catalyst-search 的能力边界，便于每次输出前核查。
> Referenced by `SKILL.md`; defines catalyst-search's capability boundaries for pre-output checks.

## 可获取 | Obtainable
- ✅ 开放获取（OA Gold/Green/Hybrid）论文：核实 WebFetch 实际可访问的全文与许可
  - Open-access (OA Gold/Green/Hybrid) papers: verify full-text access and the license separately
- ✅ 付费墙内论文：仅使用可核实的公开摘要、元数据、DOI（ScienceDirect/Elsevier/Wiley/Nature/Springer 等）
  - Paywalled papers: use only accessible abstracts, metadata and DOIs (ScienceDirect/Elsevier/Wiley/Nature/Springer, etc.)
- ✅ **摘要可用于初筛**。核对定量指标须查阅包含该数值与条件的原始段落或图表
  - **Use abstracts for screening**. Verify numerical results in the source passage or figure reporting their conditions

## 不可为 | Out of scope
- ❌ 不能"API 直连"批量下载付费墙内全文（需机构订阅凭证，本环境无）
  - Cannot "API-direct" bulk-download paywalled full texts (requires institutional subscription credentials, unavailable here)
- ❌ 不得编造文献；引用必须 WebFetch 实证 DOI/摘要
  - Must not fabricate literature; citations must be WebFetch-verified at DOI/abstract level
- ❌ 不提供催化剂设计建议（由 catalyst-design 负责）
  - Does not provide catalyst design advice (handled by catalyst-design)

## 与其他能力分工 | Division of labor
- 仅使用 WebSearch(academic) 与 WebFetch 两类通用工具能力
  - Uses only the two generic tools WebSearch(academic) and WebFetch
- 不内置、不复制任何其他专用检索工具的内部接口与字段定义
  - Does not build in or copy the internal interfaces/field definitions of any other specialized search tool

## 注意事项 | Notes
- 多重 AND 组合过苛易返回空，宜放宽或拆组
  - Over-strict AND combinations easily return empty; relax or split groups
- 输出末尾注明检索来源（开放网络）与可获取状态（已获取 / 在线 / 付费 / 手动）
  - Note search source (open web) and availability (obtained / online / paywalled / manual) at end of output
- 检索结果字段差异大，WebSearch 返回块需自行解析标题/作者/来源/年份
  - Search-result fields vary widely; parse title/authors/source/year from WebSearch blocks yourself
