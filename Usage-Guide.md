# Usage Guide

This guide walks through each tab of the Negotiation Test sheet from a GM perspective, followed by a section on player visibility.

---

## Creating a Negotiation Test

1. Open the **Items** sidebar tab in Foundry VTT.
2. Click **Create Item**.
3. Choose the type **Negotiation Test** and enter a name.
4. Click **Create Item** to open the sheet.

You can organize, duplicate, and import/export Negotiation Test items through Foundry's built-in compendium tools.

---

## Overview Tab

The Overview tab contains four **ProseMirror rich text editors**:

| Field | Purpose |
|---|---|
| **Overview** | Narrative framing for the scene — background, NPC goals, stakes |
| **Success** | What the party gains on a full success |
| **Partial Success** | What the party gains on a partial success |
| **Failure** | Consequences if the negotiation fails |

**To edit:** Click anywhere in an editor field. The ProseMirror toolbar appears. Type or paste your content.

**To save:** Click outside the editor. Content saves automatically on blur — no save button needed.

> Players see read-only enriched HTML in these fields. Content is always available to players who can open the sheet.

---

## Participants Tab

The Participants tab manages everyone involved in the negotiation.

**Adding participants:**

- **Drag & drop** an Actor from the Actor sidebar directly onto the sheet to add them as a participant.
- Click **Add PC** or **Add NPC** to create a manual participant row without an Actor link (useful for NPCs or PCs not yet created as Actors).

**Participant table columns:**

| Column | Detail |
|---|---|
| Name | Populated from the linked Actor, or editable for manual participants |
| Kind | PC or NPC |
| Role | Free-text role label |
| Active | Toggle whether this participant is currently active |
| Remove | Delete the participant row |

> Only one NPC participant is supported per negotiation. Dragging a second NPC will replace the first.

---

## NPC Profile Tab

The NPC Profile tab tracks the negotiating NPC's state.

### Interest & Patience

- **Interest**: How interested the NPC is in reaching a deal. Displayed with min/max range.
- **Patience**: How many more arguments the NPC will hear before the negotiation ends. Displayed with min/max range.

Edit these directly in the number inputs — changes save automatically via the form's `submitOnChange` behaviour.

### Motivations

Motivations are things the NPC cares about. When a PC argument successfully appeals to a motivation, Interest can increase.

**To add a motivation:**
1. Select a motivation from the dropdown.
2. Click **Add**.

**To reveal a motivation to players:**
- Check the **Revealed** checkbox next to the motivation. Players immediately see the motivation name in their session.

**To remove a motivation:**
- Click the remove button on the motivation row.

### Pitfalls

Pitfalls are topics that anger or offend the NPC. Triggering a pitfall reduces Interest or Patience.

The Pitfalls list works identically to the Motivations list: add from dropdown, toggle Revealed, remove individually.

---

## Actions Tab

The Actions tab is where the negotiation scene is run in real time.

### GM Control Buttons

| Button | Effect |
|---|---|
| **Start** | Marks the negotiation as active and clears any stopped/resolved state |
| **Stop** | Pauses the negotiation |
| **Resolve** | Computes and records the outcome based on current Interest and Patience |
| **Copy Summary** | Copies a formatted outcome summary to the clipboard for pasting into chat or notes |

### Add Argument

Use this form to log an argument made by a PC during the negotiation.

| Field | Detail |
|---|---|
| PC | The arguing character (select from active PC participants) |
| Tier | Roll tier: 1 (Tier 1), 2 (Tier 2), or 3 (Tier 3) |
| Argument Type | The type of argument made |
| Motivation Used | Which NPC motivation the argument appealed to (optional) |
| Pitfall Triggered | Whether a pitfall was triggered (optional) |
| Reveal to Players | Whether to show this entry in the player's view immediately |

Click **Add** to log the entry. The entry appears in the Action Log below.

### Add Discovery

Use this form to record a Discovery test (when a PC tries to learn a motivation or pitfall).

| Field | Detail |
|---|---|
| PC | The discovering character |
| Tier | Roll tier of the discovery attempt |
| Reveal to Players | Whether to show this entry immediately |

### Action Log

The Action Log shows the full timeline in chronological order.

- **GM view**: All entries, revealed or not.
- **Player view**: Only entries with **Reveal to Players** checked.

Each entry displays the actor name, entry type badge (Argument or Discovery), tier, and effects text.

---

## Player Visibility

Players can access a Negotiation Test sheet by:

1. Opening the Item from the Items sidebar (if they have **Observer** or **Owner** permission on the item).
2. The GM can also use macros or custom scene journal links to share access.

**What players see per tab:**

| Tab | Player View |
|---|---|
| Overview | All four outcome fields rendered as read-only enriched HTML |
| Participants | Full participant list |
| NPC Profile | Interest and Patience values; only motivations/pitfalls with **Revealed** checked |
| Actions | Only action log entries with **Reveal to Players** checked |

---

## Tips

- **Prepare before the session**: Fill in Overview, Participants, and NPC Profile before you open the negotiation. Use Start when the scene begins.
- **Reveal strategically**: Don't reveal motivations until the party has discovered them in-fiction. The Revealed toggle keeps your preparation hidden until the right moment.
- **Use the Action Log as a record**: Even if you don't reveal every entry to players, the log gives you a complete record of arguments and discoveries you can reference post-session.
- **Duplicate items for reuse**: If the same NPC appears in multiple sessions, duplicate the item and adjust Interest/Patience without losing your narrative notes.
