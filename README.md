# MITNCR 1.0

**MIT No Claude — Reciprocity Edition**

[Read the license](LICENSE) · [Get the single file](https://raw.githubusercontent.com/HunLuanZhiZhu/mitncr/main/LICENSE) · [Discuss the draft](https://github.com/HunLuanZhiZhu/mitncr/issues)

Everyone can use the software under **AGPLv3**. An independent, MIT-style
option allows proprietary distribution for eligible users and uses.
That option excludes Anthropic, covered Claude processing, and certain
versions developed with its results.

**Status** — Public discussion draft. MITNCR has not been submitted to or
approved by the Open Source Initiative (OSI). The custom option has not
been reviewed by counsel. [AGPLv3](https://opensource.org/license/agpl-3.0)
is independently OSI-approved.

## Why name Claude?

We want people who build AI tools to keep AI research open to independent
developers. This proposal puts that choice in front of teams deciding
which tools may read their code. It preserves an AGPLv3 path for everyone,
including Anthropic. The invitation in Section 0 is entirely optional.

## Which option applies?

Assume the developer is independent of Anthropic and otherwise eligible.

| What happens | Can I rely on the permissive option? |
| --- | --- |
| I subscribe to Claude but use it on a different project. | Yes. |
| I ask Claude about an algorithm without sharing protected code. | Yes. |
| I knowingly let Claude Code index the covered source. | No for that processing, even if I keep no edits. |
| My editor routes a substantial part of the code to Claude and I know it. | No for that submission, even through a third party. |
| I incorporate a fix based on that review. | No for my use of the covered work in versions retaining that change. |
| I start again from an eligible revision and develop the fix independently. | Yes, if I meet the other terms. |

Using Claude does not automatically publish a repository or change the
license of your own code. Check whether you have permission **before**
sending code to a service. Under Option A, conveying copies can carry
source obligations. Section 13 also requires those who modify the program
to prominently offer corresponding source at no charge to users interacting
with the modified version remotely over a network, if it supports that
interaction. Read the [full terms](LICENSE) for the applicable conditions.

## Try it in a project

1. Confirm you have authority to offer both options for the covered code.
   Check third-party licenses and obtain permission from contributors where needed.
2. Copy [LICENSE](LICENSE) into the project root and replace `[YEAR]` and
   `[COPYRIGHT HOLDER]` at the top. Keep the appended AGPL text intact.
3. Identify the covered files, publish their source, and clearly mark
   third-party exceptions. Ask contributors to agree to both options.

Only the license file is needed to carry the terms. This README is a guide.
Do not label the project simply `MIT`. `MITNCR-1.0` is a project label.

## Help review the draft

Would a developer know when an editor sends code to Claude? How should
Section 5 handle a patch independently recreated after a review? Please
[open an issue](https://github.com/HunLuanZhiZhu/mitncr/issues/new) with
a concrete example and suggested wording. Avoid posting private code.

Inspired by [MITNC](https://github.com/the-shop/mitnc) and community
discussion of [the Open Source Definition](https://opensource.org/osd).
This is an independent proposal. Seek legal advice before adoption.
