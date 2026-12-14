---
name: cawg-meeting-notes
description: Create or update CAWG meeting notes in AsciiDoc from a Zoom/VTT transcript, chat log, meeting recording link, and participant screenshots.
---

# CAWG Meeting Notes

Use this skill after each CAWG meeting to produce the repository's meeting-note page.

## Inputs

Collect or resolve:

- Meeting date.
- Zoom meeting recording URL.
- Recording duration.
- Zoom `.vtt` transcript, preferably `Recording.transcript.vtt`.
- Zoom chat export (`.txt`).
- Participant screenshots covering the full attendee list.
- Existing agenda or previous meeting page for context.

Ask for missing inputs before drafting only if they cannot be inferred from the repository or attachments.

## Workflow

1. Read `docs/modules/meeting-notes/pages/template.adoc`.
2. Read the three or four most recent CAWG meeting pages and match their tone and structure.
3. Confirm the output path:
   - Regular CAWG meeting: `docs/modules/meeting-notes/pages/YYYY-MM-DD.adoc`.
   - Task-force meeting: follow the existing naming convention, such as `2026-01-05-trust-tf.adoc`.
4. Use the recording URL and duration in the `Meeting recording` section.
5. Compile attendees from every participant screenshot:
   - Include a person's name and organization when shown.
   - Preserve an organization already established by the repository.
   - Check prior meeting pages for organization names when the screenshot or transcript identifies only a person.
   - Prefer the most recent explicit affiliation in prior meeting notes.
   - Use `Unidentified dial-in participant` for an unidentified dial-in.
   - Do not infer attendance from the transcript alone.
6. Read the chat log for URLs, corrections, participant context, and action items.
7. Read the transcript and map it to the established agenda:
   - Start meeting
   - New members introduction
   - Review previous action items
   - Readout from trust task force
   - Readout from UX task force
   - Readout from vLEI task force
   - Readout from definitions task force
   - Consent or demonstration material
   - Review active PRs
   - Review/triage new issues
   - AOB
   - Add agenda sections only when the transcript establishes a meaningful topic.
8. Write concise, factual meeting notes:
   - Preserve the sequence of discussion.
   - Include timestamps in `🎥 _HhMm'Ss":_` style, consistent with recent pages.
   - Summarize material discussion instead of quoting long transcript sections.
   - Distinguish decisions, proposals, motions, and unresolved questions.
   - Capture links from the chat or transcript as AsciiDoc links.
   - Preserve uncertainty where the transcript does not establish consensus.
9. Extract explicit action items:
   - Format as `*ACTION:* Person to perform the action.`
   - Assign an action only when the transcript or chat clearly identifies responsibility.
   - Mark previous action items as `-> DONE`, `-> NOT DONE`, or another accurate status.
10. Replace the existing meeting page if it is a placeholder or revise only the relevant sections if it already has substantial content.

## Output requirements

- Use valid AsciiDoc.
- Keep the heading structure compatible with Antora.
- Use `== Meeting notes` followed by agenda `===` sections.
- Do not invent participants, links, decisions, or action owners.
- Prefer information in the transcript and chat over inference.
- Link pull requests and issues by their repository and number.
- Keep the result at a comparable detail level to recent CAWG meeting pages.

## Validation

Before finishing:

- Confirm the filename and meeting date.
- Check that every `*ACTION:*` has a responsible person.
- Check that every placeholder or agenda stub is resolved or intentionally omitted.
- Scan for broken AsciiDoc headings or list formatting.
- Review the diff against the previous page and ensure unrelated content was preserved.
