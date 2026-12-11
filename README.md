# Personal Injury AI Skills

A collection of AI skills for plaintiff-side personal injury attorneys. Each skill is a set of instructions that teaches Claude how to carry out a specific litigation task the way a careful PI lawyer would.

## Skills

| Skill | What it does |
|---|---|
| [discovery-objections-responses](skills/discovery-objections-responses/SKILL.md) | Drafts the plaintiff's objections and responses to discovery served by the defendant (interrogatories, requests for production, requests for admission, requests for disclosure). Builds a sourced case fact sheet, a request-by-request objection analysis, attorney flags, and a court-ready .docx draft. Includes a Texas rule map and federal guidance. |

## Installation

### Claude Code

```
/plugin marketplace add spartyesq/personal-injury-ai-skills
/plugin install personal-injury-ai-skills@personal-injury-ai-skills
```

### Claude.ai (web or desktop)

1. Download the skill folder you want (for example, `skills/discovery-objections-responses`).
2. Zip the folder.
3. Upload it in **Settings → Capabilities → Skills**.

## Important

These skills help draft documents. They do not provide legal advice. Every output is a draft that a licensed attorney must review, verify, and sign. Rule citations are marked `[VERIFY]` where they need to be checked against the current rules, and the skills never cite case law the user has not supplied.

Do not upload privileged or confidential client information to any AI service unless your engagement terms, your jurisdiction's ethics rules, and the service's data-handling terms allow it.

## Contributing

Issues and pull requests are welcome. Skills should be jurisdiction-aware, should not fabricate facts or authority, and should contain no firm-specific or client-specific information.

## License

Apache 2.0. See [LICENSE](LICENSE).
