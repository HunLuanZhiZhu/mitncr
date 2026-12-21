# MITNCR 1.0

![MIT 禁用 Claude · 互惠版](assets/mitncr.svg)

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="LICENSE">许可证全文</a> · <a href="#三个思想来源">思想来源</a> · <a href="https://github.com/HunLuanZhiZhu/mitncr/issues/new">参与讨论</a>
</p>

**MIT No Claude — Reciprocity Edition（MIT 禁用 Claude · 互惠版）** 是一项双重授权提案：通过差异化的宽松授权资格，鼓励开发者减少对 Claude 的依赖，同时为所有人保留独立的 AGPLv3 授权路径。

> 你有选择开发工具的自由，我们也有决定以什么条件分享劳动成果的自由。

## 三个思想来源

| 思想来源 | 核心思想 | MITNCR 的继承与发展 |
| :--- | :--- | :--- |
| [MITNC — MIT No Claude](https://github.com/the-shop/mitnc) | 对 Anthropic 排除宽松授权 | 将限制扩展至特定 Claude 处理行为及受影响版本，但保留普遍适用的 AGPLv3 路径。 |
| [FAMIT — Fuck Anthropic MIT](https://github.com/huangxp12/FAMIT) | 以讽刺性仪式表达抗议 | 保留第 0 节默念三次的邀请，但完全自愿，不构成任何授权条件。 |
| 社区提出的 AGPLv3 + 独立宽松授权构想 | 以双重授权协调研究自由与差异化许可 | 将 TravailleursNuit 提出的思路发展为单文件、两条独立授权路径；以宽松授权资格形成互惠激励。 |

MITNCR 并非要取代 MITNC 或 FAMIT，而是探索同一问题的另一种解决方案。我们希望独立研究者能够自由研究和构建人工智能系统，并希望开发团队在选择代码处理工具时考虑 Anthropic 对研究自由的限制。

## 两条独立的授权路径

| | 授权 A · AGPLv3 | 授权 B · 条件式类 MIT |
| :--- | :--- | :--- |
| 适用主体 | 所有人，包括 Anthropic 和 Claude 用户 | 符合第 3 节资格条件的主体 |
| Claude 处理 | 无额外的 Claude 专属限制，遵守 AGPLv3 自身条款 | 不覆盖第 4 节规定的处理行为及第 5 节规定的受影响版本 |
| 分发修改版本 | 遵守 AGPLv3 适用的源码及声明义务 | 符合条件时可闭源分发，按第 2 节保留声明及完整许可证 |

**不使用 Claude 处理受保护代码？符合条件时可享受类 MIT 的宽松授权。使用 Claude 进行受限制的处理？仍可选择 AGPLv3，但不能对相应行为或受影响版本依赖授权 B。**

授权 B 不是标准 MIT 许可证。两条授权相互独立，授权 B 的限制不附加于授权 A。

## 如何选择授权？

针对具体行为或版本，依次检查第 3 节排除主体、第 4 节 Claude 处理行为和第 5 节保留处理结果的版本。流程图中，回答“是”向右，回答“否”向下。授权 A 始终可选。

<p align="center">
  <img src="assets/decision.svg" width="620" alt="授权判断流程图：检查排除主体、Claude 处理及保留结果的版本。" />
</p>

### 使用 Claude Code 的典型情形

| 行为 | 授权 B 是否覆盖 |
| :--- | :--- |
| 安装 Claude Code 或订阅 Claude | 仅此行为不影响资格 |
| 不提供受保护代码，仅询问一般性问题 | 可以，仍须符合其他条件 |
| 明知 Claude Code 会索引受保护源码而启用索引 | 不覆盖该索引行为 |
| 丢弃 Claude 的回复 | 不会使此前提交行为重新获得授权；其他符合条件的未修改版本仍可使用 B |
| 使用回复结果修改代码 | 不覆盖你对受影响版本及保留相关修改的后续版本的权利行使 |
| 返回符合资格的版本，不使用相关结果，独立开发修复 | 可以，仍须符合其他条件 |

<details>
<summary><strong>如果编辑器自动选择模型呢？</strong></summary>

第 4 节适用于作品或其受版权保护表达的实质性部分。当你知道或根据产品文档、配置理应知道工具会将其提交给 Claude 处理时，相关行为不受授权 B 覆盖。通过 API、编辑器或模型路由等中介访问同样可能适用。

</details>

<details>
<summary><strong>使用 Claude 就必须公开整个仓库吗？</strong></summary>

不是。一次请求不会自动改变你自己代码的许可证。应在提交代码之前确认授权。授权 A 下，传递副本可能产生源码提供义务；根据 AGPLv3 第 13 节，如果你修改程序且修改版本支持远程网络交互，应向通过网络与其交互的用户显著提供免费获取对应源码的机会。具体以 AGPLv3 条款为准。

</details>

## 如何采用 MITNCR

1. 确认你拥有提供两种授权所需的权利，并处理第三方代码及贡献者授权。
2. 复制 [LICENSE 单文件模板](https://raw.githubusercontent.com/HunLuanZhiZhu/mitncr/main/LICENSE)，替换顶部的年份和版权持有人占位符，保留完整 AGPLv3 附文。
3. 标明受许可证覆盖的文件，提供源码，并向贡献者解释两种授权选项。使用 MITNCR-1.0 作为项目标识，不要简单标注为 MIT。

## [1.1 草案](drafts/MITNCR-1.1-draft.txt)

1.1 是独立的征求意见草案，现行 1.0 文件保持不变。

- 恢复 MIT 许可证的授权、声明保留及免责声明三个核心段落，仅调整换行。
- 明确授权 B 的声明保留要求适用于所有副本或实质性部分，包括私人副本；分发时须附完整许可证文件。
- 保留第 3–5 节对整个宽松授权（包括再授权）的资格限制，不单独提供标准 MIT 授权。
- 授权 A 及完整 AGPLv3 文本不变。

## 起源与致谢

除上述三个思想来源外，感谢 [MIT License](https://opensource.org/license/mit) 提供宽松授权文本基础，以及 [GNU AGPLv3](https://www.gnu.org/licenses/agpl-3.0.en.html) 提供完整的独立授权路径。Eric S. Raymond 对 MITNC 的批评也促使我们关注[开源定义第 5 条](https://opensource.org/osd)的非歧视原则。致谢不代表相关作者认可本提案。

## 项目状态与参与讨论

MITNCR 是公开提案，尚未获得 OSI 批准，也未经过专业法律审查。1.0 已提交 OSI 审查，1.1 草案尚未提交。AGPLv3 本身已获 OSI 批准。本文为中文说明，不替代英文许可证正文。

欢迎通过 [Issue](https://github.com/HunLuanZhiZhu/mitncr/issues/new) 提供具体使用情形、条款编号及修改建议，请勿上传私人代码。

如果你认同这种互惠式授权思路，欢迎为项目点亮 Star、分享或参与讨论。
