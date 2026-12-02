# Release Planning

A Claude Project that sets up communications and release notes for new or updated Weave Accreditation functionality.

## How it works

1. Start a session in the Release Planning project and upload (or link) the feature's PRD. Claude won't start without one.
2. Claude uses the **Release Support Kit** skill to gather the related Jira stories and build a set of release docs, one for each team that uses them:
   - **Release Hub**: shared facts, technical details, document status, and open questions
   - **Support Playbook**: Zendesk FAQs, troubleshooting and escalation, and macros
   - **In-App Copy**: Pendo guided tour, contextual tips, and banner copy
   - **Customer Release Content**: release notes and help-center article
   - **Team Enablement Brief**: for CS, Sales, and Support
   - **Accreditor Announcement**: email drafted in Jen's voice
3. Claude runs a QA pass across all the docs, then saves copies to a feature subfolder in the Needs Review Google Drive folder.

Anything Claude can't confirm from the PRD, Jira, or Jen is marked **[Confirm]** and kept out of customer-facing docs.

## Contents

| File | What it is |
|---|---|
| [`project-instructions.md`](project-instructions.md) | The project's custom instructions |
| [`skills/release-support-kit/SKILL.md`](skills/release-support-kit/SKILL.md) | The Release Support Kit skill the project runs on |

## Notes

- The Drive folder ID in the skill is replaced with a `<NEEDS_REVIEW_FOLDER_ID>` placeholder because this repo is public.
- The project also uses Jen's personal writing-style skill (`my-writing-style`) and the `weave-document-style` skill. Those aren't included here.
