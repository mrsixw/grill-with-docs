# Grill With Docs Skill

Interview a user until a plan is specific enough to implement, then capture the
vocabulary and hard-to-reverse decisions that emerged as `CONTEXT.md` glossary
entries and ADRs.

It composes two other skills, which must be installed alongside it:

- [requirements-grilling](https://github.com/mrsixw/requirements-grilling) runs the interview and produces the decision record.
- [domain-context](https://github.com/mrsixw/domain-context) decides what is worth keeping and writes it, as one batch the user approves at the end.

## Attribution

Modelled on `grill-with-docs` in Matt Pocock's [skills repository][mattpocock-skills],
which composes `grilling` and `domain-modeling` the same way. This version
batches the documentation writes for approval at the end instead of writing each
term as it resolves, and keeps every decision in a decision record rather than
only in the conversation.

Matt's skills are MIT-licensed; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

[mattpocock-skills]: https://github.com/mattpocock/skills
