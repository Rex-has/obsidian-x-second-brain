# Obsidian X Second Brain

A personal second-brain vault for Obsidian, built around one workflow:

**Drop in a valuable X link → read the full thread → extract the core claims → file a structured, linked knowledge card you can actually reuse.**

Bookmarks pile up and are never reopened. This vault is the opposite: collect first, distill second, link third, act last.

## Status

Honest status, December 2026:

- Done: vault structure, five templates, dashboard, and an AI prompt library for extraction, linking, and vault Q&A.
- In progress: the ingestion step that turns an X link into a filled summary / knowledge card automatically.
- Planned: use Grok search (`x_search`) to read X threads and replies end to end, then summarize into the templates below. On my current Grok plan `x_search` is not available in headless sessions, which is the gap this project is built to close.

This repository is a sanitized public template of my private vault. Personal notes are not included.

## Vault structure

Open the `vault/` folder in Obsidian (**Open folder as vault**).

| Folder | Purpose |
| --- | --- |
| `00_Inbox` | Quick capture. Everything lands here first. |
| `01_Daily` | One daily note per day: goals, learning, capture, review. |
| `02_Projects` | Active / Pending / Completed projects. |
| `03_Areas` | Long-term areas of responsibility. |
| `04_Resources` | Articles, books, videos, courses, websites, GitHub repos. |
| `05_Knowledge` | Distilled knowledge cards, one idea per note, linked together. |
| `06_Archives` | Finished or inactive material. |
| `07_Templates` | The five templates below. |
| `08_AI` | Prompt library for extraction, linking, and vault Q&A. |
| `09_Attachments` | Images and files. |
| `10_Dashboard` | Home note with entry points and principles. |

Folder depth stays shallow; fine-grained classification is done with tags and bidirectional links, not more folders.

## Templates

In `vault/07_Templates/`:

- **内容总结模板 (source summary)** — `url`, `author`, overview, core claims, key facts, notable quotes, my thinking, what can become knowledge, related notes.
- **知识卡片模板 (knowledge card)** — one-line summary, core claims, detailed explanation, my understanding, practical use, related knowledge, sources.
- **快速收集模板 (quick capture)** — source, raw content, why it is worth saving, first thoughts, processing checklist.
- **每日笔记模板 (daily note)** — goals, learning, capture, ideas, done, tomorrow, review.
- **项目模板 (project)** — goal, background, status, tasks, resources, progress, problems, outcome.

See `vault/05_Knowledge/示例-X帖子知识卡片.md` for a labelled example of an X post turned into a knowledge card (placeholder link).

## AI prompt library

`vault/08_AI/AI提示词库.md` contains three prompts, in Chinese:

1. **Knowledge extraction** — turn source material into a Markdown knowledge card; separate facts, opinions, and speculation; suggest applications and links.
2. **Knowledge linking** — find similar, complementary, or conflicting notes and propose bidirectional links with reasons.
3. **Vault Q&A** — answer from the vault first, cite note names, separate vault content from external inference, and name knowledge gaps.

## Principles

1. Do not over-classify. A knowledge base is not an archive.
2. Do not only collect. Value comes from understanding, not saving.
3. Do not let AI replace thinking. AI organizes, retrieves, and links; judgment stays human.
4. Keep secrets out. Passwords, keys, and private account material never belong in the vault or in an AI index.

## Roadmap

- [x] Vault structure, templates, dashboard, prompt library
- [ ] X link ingestion: read thread + replies, fill the source-summary template
- [ ] Auto-link new cards to related existing notes, with reasons
- [ ] Vault Q&A grounded in note citations

## License

MIT. See [LICENSE](LICENSE).
