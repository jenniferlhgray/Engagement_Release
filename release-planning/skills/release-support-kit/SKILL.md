---
name: "release-support-kit"
description: "Turn a feature PRD and its Jira stories into a set of release docs by team: Release Hub, Support Playbook, In-App Copy, Customer Release Content, Team Enablement Brief, Accreditor Announcement. Use when Jen asks for support docs or release materials from a PRD."
---

# Release Support Kit

Build release materials for a Weave Accreditation feature from its PRD, as **separate Claude Docs, one per team that acts on them**, plus a **Release Hub** that holds the shared facts and links everything together. Jen reviews the docs, then copies go to a feature subfolder in her **Needs Review** Google Drive folder.

The workflow: find the PRD, gather the related Jira stories, pick documents, build the Hub (fact base and technical details first), draft each team doc from the Hub, run QA across all docs, then save.

## 1. Find the right PRD version

- Jen often has several copies of a PRD (a .md upload, converted Google Docs, older drafts). Search Drive for the feature name (`title contains '<Feature>'`) and check `modifiedTime` on each match.
- Use the most recently modified Google Doc unless Jen links a specific one. Tell her which version you used, with its edit date and time.
- Read it with `read_file_content` and `includeComments: true`. Open comments often flag sections that are stale or being removed.

## 1b. Gather the related Jira stories

The Hub's technical details come from the Jira stories behind the feature, so collect them before building anything.

- **Check the PRD first.** Look for Jira keys (e.g. `WEA-123`) or Jira links anywhere in the PRD, including a linked-stories or references section and comments.
- **Check the chat.** Use any keys or links Jen has already shared.
- **If none turn up, ask Jen** to share the story keys or links in the chat, or add them to the PRD, so you can read them. Mention any epic too, since its child stories often carry the detail. Wait for her answer before building the Hub. If she says there are no stories, go ahead and note "No Jira stories provided" in the Hub.
- **Read each story** with the Atlassian Jira tools (`getJiraIssue`, and `listJiraIssueComments` for comments). For an epic, find its child stories with `searchJiraIssuesUsingJql` (`parent = <KEY>`) and confirm with Jen which ones are in this release. Pull out:
  - summary, status, fix version or target release
  - description and acceptance criteria
  - technical decisions and caveats in comments
  - linked issues (especially open bugs and blockers) and linked Confluence specs (read those with `getConfluenceContent`)
- **If a story can't be read** (permission error or not found), tell Jen which key failed and ask her to paste the relevant content into the chat instead.
- **Read only.** Never edit, comment on, or transition Jira issues as part of this skill.

## 2. Pick documents

Before building, ask Jen which documents she wants (AskUserQuestion, multi-select). Suggest a default based on release size, and skip the question if her request already names them. The Release Hub is always created.

| # | Document | Audience | Suggested default |
|---|---|---|---|
| 0 | Release Hub | Jen, plus anyone needing the full picture | Always |
| 1 | Support Playbook | Support team (Zendesk) | Always |
| 2 | In-App Copy | Whoever builds the Pendo guides (currently Jen) | Any UI change |
| 3 | Customer Release Content | Whoever publishes release notes and help articles (currently Jen) | Medium and large releases |
| 4 | Team Enablement Brief | CS, Sales, Support | Medium and large releases |
| 5 | Accreditor Announcement | Jen (sent as her) | Large releases, or features that change accreditor workflows |

Size guide: **small** = a tweak to an existing screen; **medium** = a new capability inside an existing workflow; **large** = a new workflow, an AI feature, or anything that changes what accreditors see or submit.

Keep docs 2 and 3 separate even though Jen currently owns both. Someone else may step in for either one, so each must stand on its own.

## 3. Shared conventions for every doc

- **Title:** `<Feature> — <Document name>` (e.g. `Check Evidence — Support Playbook`).
- **Byline:** as-of date and Jen.
- **Intro (no heading), 2–3 sentences:** what this doc is for and who uses it, a link to the Release Hub, and what the **[Confirm]** marker means.
- **Self-contained:** someone picking up the doc cold should be able to act on it without reading the PRD or the other docs. Repeat the facts they need rather than pointing elsewhere for them.
- **Open items for this doc** (last section): only the [Confirm] items that affect this doc, each linking back to the Hub's master list.
- Match the product's UI copy exactly (button names, badges, statuses, menu paths), and keep the plain, action-first voice. Customer-facing docs (3, 5) use customer language. Internal docs (1, 4) can name teams and causes.

## 4. Build the Release Hub first

Create the Hub before the team docs; they all draw from it. Sections:

1. **Sources:** PRD link, the version used, and its edit date. Then the Jira stories used: table of Key | Summary | Status | Fix version | Link. If no stories were provided, say so.
2. **Document status:** table of Document | Owner | Status (Draft / In review / Approved / Published) | Link. Owner defaults to the audience in step 2; for docs 2 and 3 it's Jen unless she names someone else. Fill in links as each doc is created.
3. **Fact base:**
   - **Key facts:** what it does, where it lives, who can use it, who sees results, limits, whether it's advisory, and what's out of scope.
   - **UI glossary:** table of Term | Type (button, badge, status, menu path, error) | Exact text | Meaning.
   - **Escalation owners:** which issues go to Product, Engineering, or Security/Compliance.
4. **Technical details** (from the Jira stories; skip if none were provided). Internal reference for Support, CS, and whoever builds guides. Use H3s, dropping any that don't apply, and tag each point with its story key:
   - **How it works:** processing steps, inputs and outputs, timing (e.g. how long a run takes, sync or async)
   - **Limits and validation:** file types, sizes, counts, rate limits, and what happens when one is hit
   - **Errors and edge cases:** each error state, its cause, and the expected behavior (feeds the Support Playbook's troubleshooting table)
   - **Roles and permissions:** who can see and do what
   - **Data handling and AI:** what data is stored, processed, or sent to a model, as the story states it. Anything here needs Security/Compliance sign-off before it reaches a customer.
   - **Rollout:** feature flags, phased release, environments, and dependencies
   - **Known issues:** open bugs and blockers linked to the stories, with status
   - **PRD vs. Jira differences:** table of Topic | PRD says | Jira says | Story. Every row also goes into the master open questions as [Confirm].
5. **Master open questions:** a checklist of every [Confirm] item (anything resting on a PRD `[ASSUMPTION]` or `[NEEDS INPUT]`, open comments, or design-only constraints), noting which docs each one affects and who owns the follow-up. Check items off as Jen answers them.

## 5. Draft the team docs

**1. Support Playbook** (Support team)
- **Zendesk FAQs:** customer-facing voice so agents can answer directly. Bold question, answer on the next line. Group under H3s, dropping any the feature doesn't need:
  - Getting started (what it is, where to find it, who can use it, who can see results, whether it's advisory)
  - What it looks at (inputs, scope, file types, size limits)
  - Understanding the results (a table of each status or badge: section, badge, what it means, what to do; then one FAQ per confusing status or flag)
  - Fixing and re-running
  - Feedback, privacy, and trust (including AI use and data handling)
- **Troubleshooting and escalation:** one table: Customer reports | Likely cause | Agent response. Self-serve rows first, then escalations (to Product, Engineering, or Security/Compliance). Add a short note under the table on any design placeholders agents might see in demos or screenshots.
- **Macros:** one macro for each of the 5–8 most likely tickets, built from the FAQ and troubleshooting rows. Table: Macro title | Use when | Reply body | Internal note / tags. Titles follow `<Feature> – <issue>`. Replies start with the answer, use `{{ticket.requester.first_name}}` rather than any name, and end with a next step. Escalation macros acknowledge the issue and set expectations; they never promise a fix date.

**2. In-App Copy** (Pendo guide builder)
- **Build notes** (first): which pages or screens the guides target, audience or role targeting, and the go-live dependency (the feature must be live before guides publish).
- **Guided tour:** table of # | Anchor | Title | Body | Button. 4–5 steps, each under 25 words.
- **Contextual tips:** table of Trigger | Anchor | Copy. Each shown once, when relevant.
- **Release banner (optional):** Headline, Body, CTA, each on its own line.
- **Tour guidelines:** show once per user, dismissible and replayable, anchoring rules, and advisory framing for AI features.

**3. Customer Release Content** (release notes and help center publisher)
- **Publishing notes** (first): where each piece goes, and the order (help article first, so release notes and the announcement can link to it).
- **Release notes:** headline, a 2–3 sentence **What's new**, a **Why it matters** line in the accreditor's terms, and a **Where to find it** line with the exact menu path. No internal names, ticket numbers, or roadmap hints.
- **Help-center article:** Overview, Before you start (roles, permissions, prerequisites), numbered steps using exact UI labels, Understanding your results (the same status table as the Support Playbook), Troubleshooting (customer-safe rows from the Support Playbook only), Related articles. Mark screenshot spots as `[Screenshot: <what it shows>]`.

**4. Team Enablement Brief** (CS, Sales, Support)
- TL;DR (2 sentences)
- What shipped, and what didn't (out-of-scope items from the PRD, so nobody promises them)
- Who it affects (roles and accreditor types; no customer names or contacts)
- Demo script: 4–6 click-path steps, with what to say at each
- **Account manager talking points:** 4–6 bullets for calls, plus answers to the two or three questions accreditors are most likely to push on (often AI use, data handling, and whether it changes their review standards)
- Known limits
- Where to send questions (escalation owners)

**5. Accreditor Announcement** (Jen)
- Load `my-writing-style` before drafting; this goes out as Jen.
- **Email:** subject line, then a body under 150 words: what's new, what it means for their programs, one action or link (the help article), and an offer to walk through it. Use `[First name]` and `[Organization]` placeholders. Never fill in real contact names or emails.
- **Send checklist:** which accreditors to include (by type or segment, not by contact), timing relative to the release and the help article going live, and the links to include.
- Content stays in the doc. Don't create a Gmail draft.

## 6. Accuracy rules

- State as fact only what the PRD gives as a requirement, what a Jira story's acceptance criteria or a Done story confirms, or what Jen confirms. Mark everything else **[Confirm]**.
- When the PRD and Jira disagree, don't pick one. Log the difference in the Hub's PRD vs. Jira table and mark it [Confirm]. Treat details from stories that aren't Done yet as [Confirm] too, since scope can still change.
- Technical details reach the team docs in translated form: plain-language causes and fixes in the Support Playbook, known limits in the Enablement Brief, flags and targeting in the In-App Copy build notes. Story keys, ticket numbers, and internal system names stay out of customer-facing docs (3, 5).
- **Design mockups can contain placeholder content.** Constraints that appear only in the design (example error flags, file-type limits, page limits) may be illustrative. Ask Jen before treating them as real. Past example: for Check Evidence, the .xlsx "unsupported" flag and the "Partly Read / 40 pages" flag were placeholders.
- Agents, macros, talking points, and the announcement never answer data-privacy or AI-training questions without approved Security/Compliance language. Route those to escalation, and mark any draft wording [Confirm].
- AI features are advisory. Say so in the FAQs, the first-touch tooltip, the release notes, the help article, and the announcement.
- Customer-facing docs (3, 5) never include unconfirmed facts. If a [Confirm] item is still open, leave it out of those docs and note the gap under Open items.

## 7. QA pass across all docs

Run this checklist, fix what fails, then give Jen a short QA summary (what you checked, what you fixed, what's still open).

1. **UI terms:** every button, badge, status, and menu path in every doc matches the Hub's UI glossary. Search each doc for each term and its likely variants.
2. **[Confirm] coverage:** every [Confirm] marker in a doc appears in that doc's Open items and in the Hub's master list, and the Hub lists the right docs for each item.
3. **Cross-doc consistency:** limits, roles, and statuses read the same everywhere. The status table in the Support Playbook and the help article must match.
4. **Customer-safe:** docs 3 and 5 contain no internal team names, ticket numbers, unconfirmed facts, or roadmap hints.
5. **No PII:** no customer names, emails, or phone numbers anywhere; placeholders only.
6. **Length limits:** tooltip steps under 25 words, email body under 150 words.
7. **Links and status:** every doc links to the Hub, and the Hub's status table links to every doc.
8. **Jira coverage:** every error state and known issue in the Technical details appears in the Support Playbook's troubleshooting table, and every PRD vs. Jira difference is in the master open questions.
9. **House style:** apply `weave-document-style` to every doc and Drive copy.

## 8. When Jen corrects a fact

- Update the Hub's fact base first, then every doc the fact touches. Search each doc for related words before saying it's done, then re-run QA checks 1–3.
- Tell her which docs changed.
- Tell her whether the PRD or a Jira story also needs updating. Give a table: Source (PRD section or story key) | Find | Change to.
- If Jen adds a story partway through, read it, update the Hub's Sources and Technical details, and carry any new facts into the affected docs.
- Don't edit or copy the PRD, and don't edit Jira. Give her the locations so she can make the changes herself.

## 9. Save to Needs Review

- Jen's **Needs Review** Drive folder ID is `<NEEDS_REVIEW_FOLDER_ID>`. Confirm it with a folder search if a call fails.
- Look for a `<Feature>` subfolder inside it. If none exists, create one with `create_file` (`mimeType: application/vnd.google-apps.folder`, `parentId` set to the Needs Review folder).
- Upload each doc separately with Drive `create_file`: `parentId` set to the feature subfolder, `contentMimeType: text/markdown`, the doc's markdown as `textContent`, and the doc's title as the file name. Drive converts each to a Google Doc. Put Banner Headline, Body, and CTA on separate lines.
- Upload the Hub last, with its status table linking to the Drive copies.
- Check each file's metadata afterward to confirm the content landed, then give Jen the folder link.
- If any doc changes after upload, remind her that Drive copies are snapshots and offer to re-upload the docs that changed.
