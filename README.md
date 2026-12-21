# MITNCR 1.0

![MIT No Claude — Reciprocity Edition](assets/mitncr.svg)

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="LICENSE">Read the license</a> · <a href="#three-intellectual-origins">Origins</a> · <a href="https://github.com/HunLuanZhiZhu/mitncr/issues/new">Join the discussion</a>
</p>

**MIT No Claude — Reciprocity Edition (MITNCR)** is a dual-license proposal that uses differentiated eligibility for permissive licensing to encourage developers to reduce their reliance on Claude, while preserving an independent AGPLv3 licensing path for everyone.

> You have the freedom to choose your tools. We have the freedom to decide under what terms we share our work.

## Three intellectual origins

| Source | Core idea | How MITNCR builds on it |
| :--- | :--- | :--- |
| [MITNC — MIT No Claude](https://github.com/the-shop/mitnc) | Exclusion: withholding permissive licensing from Anthropic | Extends restrictions to specified Claude processing and affected versions while preserving a universal AGPLv3 path. |
| [FAMIT — Fuck Anthropic MIT](https://github.com/huangxp12/FAMIT) | Protest through a satirical ritual | Retains the invitation to repeat a phrase three times in Section 0, entirely voluntarily and without making it a licensing condition. |
| Community proposal for AGPLv3 + a separate permissive grant | Reciprocity through dual licensing | Develops TravailleursNuit's proposal into two independent licensing paths in one file, using eligibility for permissive licensing as a reciprocal incentive. |

MITNCR is not intended to replace MITNC or FAMIT. It explores another approach to the same problem. We want independent researchers to be free to study and build AI systems, and we want development teams to consider Anthropic's research restrictions when choosing tools to process their code.

## Two independent licensing paths

| | Option A · AGPLv3 | Option B · Conditional MIT-style terms |
| :--- | :--- | :--- |
| Who qualifies? | Everyone, including Anthropic and Claude users | Parties meeting the eligibility rules in Section 3 |
| Claude processing | No additional Claude-specific restrictions; follow AGPLv3 itself | Does not cover processing specified in Section 4 or affected versions specified in Section 5 |
| Distribution of modified versions | Follow applicable AGPLv3 source and notice obligations | Eligible modifications may be distributed as proprietary software; retain the notices and complete license as required by Section 2 |

**Avoid using Claude to process covered code? Eligible developers can enjoy MIT-style permissions. Choose covered Claude processing? AGPLv3 remains available, but the permissive grant does not cover the relevant acts or affected versions.**

Option B is not the standard MIT License. The grants are independent, and the restrictions in Option B do not apply to Option A.

## Which option can I use?

For a particular act or version, check excluded parties under Section 3, Claude processing under Section 4, and versions retaining processing results under Section 5. Follow **Yes** to the right or **No** down. Option A remains available throughout.

<p align="center">
  <img src="assets/decision.svg" width="620" alt="Decision flow: check excluded parties, Claude processing and versions retaining results." />
</p>

### Common Claude Code scenarios

| Action | Does Option B cover it? |
| :--- | :--- |
| Install Claude Code or subscribe to Claude | This alone does not affect eligibility. |
| Ask general questions without supplying covered code | Yes, subject to the other conditions. |
| Knowingly enable Claude Code to index covered source | No for that indexing. |
| Discard Claude's response | Does not authorize the earlier submission; otherwise eligible unchanged versions remain available under B. |
| Modify code using the response | Does not cover your exercise of rights in the affected version or later versions retaining those changes. |
| Return to an eligible revision and independently develop a fix without using the results | Yes, subject to the other conditions. |

<details>
<summary><strong>What if my editor chooses the model automatically?</strong></summary>

Section 4 applies to the Work or a substantial part of its copyrightable expression. If you know, or reasonably should know from product documentation or configuration, that a tool will submit it to Claude for processing, the relevant act is not covered by Option B. Access through an API, editor or model router may also qualify.

</details>

<details>
<summary><strong>Does using Claude force me to publish my entire repository?</strong></summary>

No. A request does not automatically relicense your own code. Check your rights before submitting code. Under Option A, conveying copies may trigger source obligations. Under AGPLv3 Section 13, if you modify the program and your version supports remote network interaction, you must prominently offer users interacting with it remotely free access to its corresponding source. The AGPLv3 terms govern.

</details>

## How to adopt MITNCR

1. Confirm that you hold the rights necessary to offer both grants, and address third-party code and contributor permissions.
2. Copy the [single-file LICENSE template](https://raw.githubusercontent.com/HunLuanZhiZhu/mitncr/main/LICENSE), replace the year and copyright holder placeholders, and retain the complete appended AGPLv3 text.
3. Identify covered files, make the source available, and explain both licensing options to contributors. Use MITNCR-1.0 as a project label rather than simply MIT.

## [1.1 draft](drafts/MITNCR-1.1-draft.txt)

Version 1.1 is a separate proposal for public comment. The current 1.0 file remains unchanged.

- Restores the three core paragraphs of the MIT License: the grant, notice requirement and disclaimer, with only line wrapping adjusted.
- Clarifies that Option B's notice requirement applies to all copies or substantial portions, including private copies; distribution requires the complete license file.
- Retains the eligibility restrictions in Sections 3–5 on the entire permissive grant, including sublicensing. No standalone standard MIT grant is offered.
- Option A and the complete AGPLv3 text remain unchanged.

## Origins and credits

In addition to the three intellectual origins above, we credit the [MIT License](https://opensource.org/license/mit) as the basis for the permissive wording and [GNU AGPLv3](https://www.gnu.org/licenses/agpl-3.0.en.html) as the complete independent licensing path. Eric S. Raymond's critique of MITNC also drew our attention to the non-discrimination principle in [Section 5 of the Open Source Definition](https://opensource.org/osd). Credit does not imply endorsement.

## Project status and discussion

MITNCR is a public proposal. It has no OSI approval and has not undergone professional legal review. Version 1.0 was submitted for [OSI review](https://opensource.org/licenses/review-process); the 1.1 draft has not been submitted. AGPLv3 itself is independently OSI-approved. The [English license text](LICENSE) governs; the Chinese README is explanatory and does not replace it.

Please [open an issue](https://github.com/HunLuanZhiZhu/mitncr/issues/new) with a concrete scenario, the relevant section and suggested wording. Do not upload private code.

If you support this approach to reciprocal licensing, consider starring the project, sharing it or joining the discussion.
