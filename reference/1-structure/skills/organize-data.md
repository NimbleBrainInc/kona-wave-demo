# Skill: Organize Data

Convert raw, unstructured files into clean, structured markdown documents.

## Process

1. Read the source file(s) completely
2. Identify all discrete pieces of information
3. Categorize and group related information
4. Choose the appropriate output format (YAML frontmatter + markdown body for entities, structured markdown for reference docs)
5. Fill in gaps where information can be reasonably inferred
6. Flag anything uncertain with a `<!-- TODO: verify -->` comment
7. Preserve the original raw file — never delete source material

## Output Standards

- Use YAML frontmatter for structured metadata
- Use markdown body for narrative content and notes
- Tables for comparison data
- Consistent date format: YYYY-MM-DD
- Currency format: $X,XXX
- Phone format: (XXX) XXX-XXXX
- Follow the directory structure defined in CLAUDE.md
