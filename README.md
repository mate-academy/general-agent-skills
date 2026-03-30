# general-agent-skills

Claude Code skills plugin for Mate academy — shared automation skills for common workflows.

## Installation

```bash
claude plugin install general-agent-skills@mate-academy
```

Or for local development:

```bash
claude --plugin-dir /path/to/general-agent-skills
```

## Available Skills

### reimbursement

Automates expense reimbursement submissions:
- Reads receipt PDFs and extracts expense data
- Copies and fills the Google Sheets expense report template
- Shares the spreadsheet with the organization
- Fills the ClickUp reimbursement form
- Hands off file upload and submission to the user

**Usage:** `/general-agent-skills:reimbursement`

**Requires:** Claude in Chrome, ClickUp MCP

## Adding New Skills

1. Create a directory under `skills/` with your skill name
2. Add a `SKILL.md` file with YAML frontmatter (`name`, `description`)
3. Optionally add a `references/` subdirectory for supporting docs
4. Update this README

## License

MIT
