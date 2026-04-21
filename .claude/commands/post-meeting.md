---
description: Post-meeting debrief from Fireflies — extracts action items and board updates
argument-hint: [client-name or meeting keyword]
model: sonnet
---

# Post-Meeting Debrief

Pull the most recent meeting transcript from Fireflies, extract action items, and prepare board updates for review. Nothing gets committed to any board until explicitly approved.

## Arguments
- $ARGUMENTS: (optional) Client name or meeting keyword to search for. If omitted, pulls the most recent transcript from today.

## Steps

1. **Find the meeting transcript:**
   - If $ARGUMENTS is provided, search Fireflies for the most recent transcript matching that keyword from today
   - If no argument, search Fireflies for all transcripts from today and present a list for the user to pick from
   - If no transcripts found today, expand search to yesterday

2. **Extract and present the following in a structured format:**

   ### Meeting Info
   - Title, date/time, duration, attendees

   ### TLDR
   - 2-3 sentence summary of what was discussed

   ### Decisions Made
   - Bullet list of any decisions or agreements reached during the call

   ### Action Items (by person)
   - Group by assignee name
   - For each item: what needs to be done + any deadline mentioned
   - Flag which items are for Fraction team vs client team

   ### Board Impact
   - **Existing tickets to update:** list any tickets on the relevant board that should have status changes or comments based on this call. Include ticket links if possible.
   - **New tickets needed:** list any new work items that came out of this call that aren't on the board yet
   - **Tickets to close:** anything that was confirmed done on the call

3. **Ask for approval before taking any action:**
   - Present all of the above and ask: "What would you like me to do? Options: (1) update the board with all of the above, (2) update specific items only, (3) just save this as notes, (4) skip"
   - Do NOT create, update, or close any tickets until the user explicitly approves
   - If the user says "update all" — proceed with all board changes
   - If the user picks specific items — only do those

## Client-to-Board Mapping
Use this mapping to determine which board to target:
- ELEVAT3 → Asana "ELEVAT3 Phase 2" board (prefer) or Jira SCRUM board
- Wealth Plan → Asana "Wealth Plan" board
- DeSpir → Asana "DeSpir Logistics" board
- OpenbooQ → Asana "ART - OpenbooQ" board
- Puff Club → Asana "ART_Puff_2025" board
- SpinXpress → Jira SPIN board
- ProNovos → Shortcut "ProNovos AI" team
- Gigz → no board (note in memory for NR summary)
- Katalyst → no board (note for follow-up)
- Capsure → TBD (new client)
- Paryani → Asana (TBD)

## Notes
- Always check for duplicate tickets before creating new ones
- Use the established prefix conventions: "V1 -", "CLIENT -", "REFINE -", "GRAY OUT -", "P1 -", "BUG:", "DISCUSS:", "DEFERRED:"
- Add comments to existing tickets with the date and update context
- When in doubt about which board or section, ask the user
