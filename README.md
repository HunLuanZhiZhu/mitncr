# MITNCR 1.0

**English** · [简体中文](README.zh-CN.md)

![MIT No Claude — Reciprocity Edition. Option A offers AGPLv3 to everyone. Option B offers conditional MIT-style terms.](assets/mitncr.svg)

<p align="center">
  <a href="LICENSE"><strong>Read the license</strong></a> ·
  <a href="https://raw.githubusercontent.com/HunLuanZhiZhu/mitncr/main/LICENSE">Get the single file</a> ·
  <a href="#origins-and-credits">Origins</a> ·
  <a href="https://github.com/HunLuanZhiZhu/mitncr/issues/new">Suggest a change</a>
</p>

**MIT No Claude — Reciprocity Edition** gives everyone an AGPLv3 option, including Anthropic. A second grant lets eligible developers distribute proprietary modifications without disclosing their source. That choice depends on who handles the code, what they send to Claude, and which changes they keep.

> [!NOTE]
> **Public draft · Approval requested.** The author sent MITNCR 1.0 to the [OSI license-review list](https://opensource.org/licenses/review-process). MITNCR has no OSI approval. [AGPLv3](https://opensource.org/license/agpl-3.0) is independently approved. The custom terms have had no legal review.

### [Preview the 1.1 draft](drafts/MITNCR-1.1-draft.txt)

The [1.0 text sent to OSI](LICENSE) remains unchanged. **1.1 is a separate proposal for comment** and has not been submitted to OSI or reviewed by counsel.

- **Restored wording.** Sections 2 and 6 reproduce the grant, notice and disclaimer from the [MIT License](https://github.com/spdx/license-list-data/blob/main/text/MIT.txt), with line wrapping adjusted.
- **Notice requirement.** Under Option B, keep the copyright notice and Sections 0–7 with the title and introductory text in all copies or substantial portions, including private copies. Include the whole file when distributing them.
- **Same eligibility rules.** Sections 3–5 still qualify the entire permissive grant, including sublicensing. The draft offers no standalone MIT license. Option A and the complete AGPLv3 text are unchanged.

## Which option can I use?

Start with one action or version. Follow **Yes** to the right or **No** down to the next question. Option A remains available throughout.

<p align="center">
  <img src="assets/decision.svg" width="620" alt="Check exclusions under §3, Claude processing under §4 and retained changes under §5. Any yes leaves only Option A for that use under MITNCR. Three no answers allow either option subject to its terms." />
</p>

For example, if you send a covered file to Claude for review under §4 and discard the response, **Option B excludes that submission**. You can still use B for an otherwise eligible, unchanged revision. If you apply the suggested fix, **check §5** for every version that keeps it.

### Compare the terms

| | A · AGPLv3 only | B · Custom MIT-style terms |
| :--- | :--- | :--- |
| **Who qualifies?** | Everyone, including Anthropic and its customers | Anyone outside the exclusions in §3 |
| **Can I send code to Claude?** | No Claude-specific restriction. Check the AGPL obligations for your use. | The grant excludes processing covered by §4 and your use of affected versions under §5. |
| **What if I distribute a modified version?** | Follow AGPLv3, including applicable source and notice requirements. | You can keep eligible changes private. Include the copyright notice and full license file as §2 requires. |

Choose either grant that covers your use. The restrictions in B apply only to B. The [full license](LICENSE) governs.

### What changes when I use Claude Code?

Suppose you maintain a private fork and qualify for Option B. You enable Claude Code to index the entire fork, ask for a fix, and then decide whether to merge it.

| Step | Does Option B cover it? |
| :--- | :--- |
| Install Claude Code or subscribe to Claude | **Still eligible.** Installation or subscription alone changes nothing. |
| Ask a general question without sharing protected code | **Yes.** No covered code enters the prompt or context. |
| Knowingly let Claude Code index the source | **No for indexing.** Discarding the response does not undo the submission. |
| Apply a fix based on the response | **No for your use of the affected version.** This includes later revisions that retain the change. |
| Return to an eligible revision and develop a fix independently, without using the response | **Yes**, if you still meet the other conditions. |

<details>
<summary><strong>What if my editor chooses the model automatically?</strong></summary>

Section 4 covers the work or a substantial part of its copyrightable expression. It applies when you know, or reasonably should know from documentation or configuration, that a tool will submit it for covered processing. Check automatic context sharing, indexing and model routing before enabling them. An intermediary can still route code to Claude.

</details>

<details>
<summary><strong>Does a Claude request force me to publish my repository?</strong></summary>

No. A request does not automatically relicense your code. Check your rights before submitting code to a service. Under Option A, conveying copies may carry source obligations. Under AGPLv3 §13, if you modify the program and your version supports remote network interaction, you must prominently offer all users interacting with it that way free access to its corresponding source.

</details>

## Use the template

1. **Check rights.** Confirm that you can offer both grants. Identify third-party exceptions and obtain contributor permission where necessary.
2. **Copy [`LICENSE`](https://raw.githubusercontent.com/HunLuanZhiZhu/mitncr/main/LICENSE).** Replace `[YEAR]` and `[COPYRIGHT HOLDER]` at the top. Keep the appended AGPLv3 text intact. The banner and README are optional.
3. **Mark the scope.** Identify covered files, make the source available and explain both choices to contributors. Use `MITNCR-1.0` as a project label. A plain `MIT` label would misstate the terms.

## Origins and credits

We want independent researchers to be free to study and build AI systems. We name Anthropic because we want teams to consider its research restrictions when deciding which tools may process their code.

| Source | What it contributed |
| :--- | :--- |
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | The name and the idea of withholding MIT-style permissions from Anthropic. MITNCR also addresses developers who send covered code to Claude and keeps Option A open to everyone. |
| [huangxp12/FAMIT](https://github.com/huangxp12/FAMIT) | The satirical three-repetition ritual in Section 0. Participation here is entirely voluntary. |
| [MIT License](https://opensource.org/license/mit) | The model for broad permissions, notice retention and a warranty disclaimer. Option B adds its own eligibility rules. |
| [GNU AGPLv3](https://www.gnu.org/licenses/agpl-3.0.en.html) | The complete, unmodified license for Option A, included in the same file. |

**Community discussion.** TravailleursNuit proposed pairing AGPLv3 with a separate permissive grant. Eric S. Raymond's critique of MITNC highlighted the non-discrimination rule in [Section 5 of the Open Source Definition](https://opensource.org/osd). These ideas shaped the draft. Credit does not imply endorsement.

## Review the draft

Does a universal AGPLv3 choice address the concerns raised by a selective second grant? How should §5 treat a patch recreated after a Claude review?

[Open an issue](https://github.com/HunLuanZhiZhu/mitncr/issues/new) with a concrete example, the section involved and your suggested wording. Please leave private code out of examples.
