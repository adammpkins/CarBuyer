# Drafts pending user review

> Queue of outbound messages the agent has drafted but should NOT send until the user approves (per autonomy tier in `criteria/negotiation-policy.md`).

**Format for each entry:**

```markdown
## <YYYY-MM-DD HH:MM> — <source>-<listing-id> — <short label>

- **Thread**: `outreach/threads/<source>-<listing-id>.md`
- **To**: <recipient>
- **Subject**: <subject>
- **Autonomy tier triggered**: review / ask
- **Reason queued**: <why this requires review>

---

<message body>

---

**User action**: approve / edit / reject
```

---

_(empty — no drafts pending)_
