# Localization workflow

Use this workflow when adding, updating, or reviewing translated project content. Apply it to plugins, virions, libraries, and their user-facing documentation when localization is in scope.

## Translate from context

- Use the exact locale list requested by the user or already supported by the project. Do not infer a locale list from a requested language count.
- Translate each string yourself from the source text and its use in the project. Inspect the related command, form, configuration, UI, or documentation so the translation matches its purpose and audience.
- Do not use machine-translation APIs, websites, or software, and do not copy machine-generated translation output. Check any human translation from another source against this project's context before reusing it.
- Use the project's established terminology and the target locale's natural wording, spelling, punctuation, and level of formality. Keep product names and technical identifiers consistent with the project.
- Preserve keys, placeholders, command names, permission identifiers, formatting codes, URLs, and other tokens that the project treats as literal. Translate only text intended for the user.

## Review translations

Ask a reviewer to check each changed locale against the source and the surrounding project behavior. The reviewer should assess meaning, clarity, naturalness, terminology, grammar, and locale conventions, and confirm that tokens remain intact. The reviewer must not use machine-translation APIs or tools to produce or verify the translation.

If no suitable reviewer is available, report which locales were translated and which still need review. Do not describe an unreviewed translation as verified.

## Check file consistency

Use scripts or tests to check structural consistency, not to translate prose. Check for missing or extra keys, placeholder mismatches, invalid formatting tokens, encoding problems, and any project-specific locale validation rules. Inspect the final diff to confirm that every changed string is intended and that unrelated translations were not rewritten.

Report the locales changed, the review coverage, and the structural checks that ran. Keep source-language changes and locale changes synchronized when keys or user-facing behavior change.
