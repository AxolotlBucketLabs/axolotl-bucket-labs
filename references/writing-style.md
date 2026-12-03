# Human-facing writing style

Read this reference when writing README files, changelogs, release notes, comments, issues, pull request text, or explanations that people will read.

## Core voice and structure

- Write as a natural, respectful, modest maintainer. Prefer active voice, concrete wording, and complete sentences.
- Keep one main idea per sentence or bullet. Remove filler, inflated adjectives, repeated conclusions, and generic introductions.
- State what the project does, what it requires, and what was actually checked. Keep headings and bullets parallel.
- Use comments to explain intent, invariants, compatibility, security, or other non-obvious constraints. Document caller-visible public API contracts and failure behavior.
- Make claims from evidence. Distinguish verified results from behavior that remains untested or unknown.
- Keep routine reviews short. Add detail when the task is an audit, security review, release review, or incident investigation.

## Punctuation

For normal English or Vietnamese project prose:

- Do not use Unicode `U+2014` or `U+2013` as sentence punctuation.
- If a dash is genuinely needed, use the ASCII hyphen `-`.
- Prefer rewriting the sentence with a period, comma, conjunction, or parentheses.
- Limit colons in normal prose. Avoid label forms such as `Status: explanation` or `Result: details`.
- Replace label forms with a complete sentence, such as `The workflow is still pending`.
- Avoid semicolon `;` in ordinary prose.
- Use a period to split independent thoughts, or use a comma with a suitable conjunction.
- Keep one main idea per sentence when a shorter sentence is clearer.
- Use straight double quotes `"` in authored prose by default.

These rules target overuse. They do not claim that a Unicode dash or semicolon is invalid in every human publication. The project style should avoid them by default because they often make generated text sound formal, compressed, or artificial.

## Runtime messages and diagnostics

Treat text sent to players, command senders, server consoles, loggers, exceptions, CLI output, and diagnostics as human-facing prose, even when the text is written inside PHP code.

Apply the same writing rules to runtime message text. Do not use semicolons or Unicode dashes in authored messages. Avoid label-shaped colons when they replace a sentence, but do not treat labels as an absolute ban.

Prefer one clear problem and one actionable next step. Explain the cause only when it helps the user decide what to do.

Choose between a sentence and a label from the output's purpose.

- Prefer a complete sentence for one result, one error, one cause, or one suggested action. Write `The PHAR was written to build/Plugin.phar.` instead of creating an isolated `Output:` label.
- Use short labels when the output is a compact status card, a help block, a table-like summary, or a result with multiple independent fields that users need to scan. Conventional headings such as `Usage` and `Options` are valid in CLI help.
- Use labels to distinguish multiple artifacts when the distinction matters, such as `Plugin output` and `Virion output`. Keep the labels short and consistent within that block.
- Use a `Next` heading only when there is a real group of follow-up actions. For one action, write the action as a direct sentence.
- Do not add labels only to make a short message look structured. Do not remove a label only because it contains a colon. Review whether it improves scanability, clarity, or machine interaction first.

Keep technical paths, versions, package names, class names, URLs, identifiers, and logger-provided metadata unchanged when they are required for diagnosis.

Do not reject PHP syntax semicolons. This rule applies to semicolons inside human-facing string content, not to PHP statements, regular expressions, generated source, or literal configuration syntax.

Review new and changed runtime messages separately from source formatting. A PHP syntax check, static analysis pass, or passing test does not prove that a message reads naturally.

## GitHub Markdown structure

Use GitHub Flavored Markdown as a semantic format. Choose the structure that helps the reader understand or act on the information. Do not add Markdown features only to make a document look richer.

- Wrap literal file names, paths, classes, interfaces, methods, functions, variables, commands, permissions, manifest keys, and versions in one pair of inline backticks.
- Use a fenced code block for multiline code, configuration, commands, logs, patches, and output that a reader may copy. Add a language tag when the language is known.
- Keep the opening and closing fence paired. Use the same fence character for both sides and do not close a block before its content ends.
- Do not place code directly in prose when the reader needs to copy it or distinguish it from the surrounding sentence.
- Use headings for document structure. Do not use bold text as a substitute for a heading.
- Use a table for small, human-facing groups of repeated fields such as commands, permissions, configuration keys, API entries, or compatibility versions when a table is easier to scan than a list.
- Use a list for independent points. Do not turn a short list into a table without a readability benefit.
- Use descriptive links and repository-relative links when they are stable. Prefer GitHub issue, pull request, commit, and file references when they give the reader useful context.
- Use `<details>` with a useful `<summary>` for long logs, optional troubleshooting, and technical detail that most readers do not need immediately.
- Use GitHub alerts only for information that affects installation, compatibility, security, migration, or another important user decision. Do not use alerts as decoration.

### Human-facing Markdown and structured data

- Use Markdown for project context, explanations, procedures, examples, caveats, and compact human-facing summaries.
- Use a Markdown table for a small and stable comparison that a human reader needs to scan.
- Do not use a Markdown table or a long bullet list as the only source for repeated records, inventories, registries, configuration contracts, API responses, compatibility data, or other structured information.
- Use JSON or YAML when repeated data is consumed by scripts, validated, generated, audited, or likely to drift as the project grows.
- Add a JSON Schema or a focused validator when the structured file is a contract that other tools or contributors must follow.
- Keep one canonical source for structured facts. Link to it from Markdown or generate the human-facing Markdown from it instead of maintaining two independent copies.
- Do not create JSON merely to replace a tiny static table that has no consumer, validation need, or likely maintenance problem.
- Do not convert every Markdown table into JSON. Choose the format from the reader, data size, update frequency, validation need, and consuming tools.

When Markdown contains another Markdown document or a nested code block, use a longer outer fence or a tilde fence. Do not wrap both levels with the same triple backtick fence. Do not extract LLM output by splitting on the literal triple-backtick delimiter because a nested fence or a backtick inside a string can truncate valid content.

Before finishing a Markdown change, inspect the raw source and the rendered result when a preview or parser is available. Check that fences are paired, inline code is closed, language tags are accurate, links are readable, tables have valid separators, and `<details>` blocks have matching tags. Correct content does not prove that its Markdown boundaries are correct.

## Reporting and review prose

- Use a short sentence instead of joining several independent thoughts with punctuation.
- Use Humanizer for a final prose pass when it is available, but preserve technical facts, links, code, metadata, and frontmatter.
- Avoid corporate, recruitment, sales, and template-like language.
- Prefer a complete sentence over a label fragment. Do not write `Status: explanation` when a direct sentence is possible.
- Do not say that something was fixed, tested, pushed, released, or verified unless that action actually happened.
- When reporting an achievement, include the relevant evidence and context instead of self-praise.

## Pull request writing

Read the target repository's pull request template and `CONTRIBUTING` guidance before drafting. Follow their required fields, validation instructions, and contribution workflow. Use repository changes and check results to fill in facts. Ask the user for any required information that cannot be verified.

If the repository has no pull request template, follow `CONTRIBUTING` and keep the title and description as short as possible, usually a specific title and one or two sentences about the change and its purpose. Do not add headings, checklists, or a `Verification` section by habit. If `CONTRIBUTING` asks for test details, include one brief, relevant sentence. Omit routine details such as commit signing and generic diff checks.

Do not use generated title or body text as final copy without reviewing it. In particular, review `gh pr create --fill` because commit messages may contain private task context or irrelevant details.

## Review and handoff discipline

Use the final report as a short record of the work, not as a transcript of the agent's internal process. Explain the observed problem, the selected change, the checks that actually ran, and the remaining uncertainty. Do not include hidden reasoning, prompt history, irrelevant research links, or a list of every file the agent inspected.

If the task involved a compatibility, packaging, release, or external system boundary, name that boundary and give its specific evidence. A local green test is not enough to claim that a hosted workflow, released artifact, or production integration was verified.

## Exceptions

Do not apply these prose substitutions inside:

- PHP, YAML, INI, JSON, Markdown syntax, shell commands, regular expressions, URLs, or identifiers.
- License text, legal text, or direct quotations that must remain faithful.
- Localized translations when the target language's normal punctuation requires another form.
- Official names, package names, version ranges, or external metadata that must remain unchanged.

## Final check

Before finalizing human-facing prose, search only the prose files and review every match manually:

```sh
rg -n '[\x{2013}\x{2014};]' README.md CHANGELOG.md docs .github
```

Also review for unnecessary label-shaped sentences such as `Status: explanation`, while allowing labels that improve a structured CLI summary or help block. Review curly quotation marks and unsupported completion claims. Do not run a blind replacement across the entire repository. A match in code, a URL, a license, a translation, or a machine-readable file may be correct.
