# Whatfix AVR • Visibility Rules

**Agent handoff · 22 December 2026 · Dashboard and Studio**

Open [Visibility-Refined-v2.html](./Visibility-Refined-v2.html) in Chrome. Keep these files together. The HTML is the working prototype and the authority for behavior. This document records decisions, implementation details and tests. It does not require the previous chat.

## Start here

1. Open the HTML directly. No build step or application backend is needed. The starting scenario is blank. Choose **Create a rule** or use the scenario picker.
2. Try **Nested roles** to see a condition inside a subgroup. Open the three dots on a role, choose **Add condition below**, and check that the new row stays inside the OR group.
3. Switch to **Studio experience** to check the same rule at narrow width. Use **Dashboard experience** to return. Changing the scenario replaces the working example. Use a fresh tab for destructive tests.
4. Treat **Save** as a temporary preview checkpoint. Keep a separate record of any example you need after reloading.

The design is approved. Preserve the compact rows, typography, spacing, connector pills, group boundaries, summary behavior and differences between the two surfaces. Make targeted changes. The earlier comparison screens and dormant code do not define the final experience.

## What the author is deciding

A rule describes when a pop-up is eligible to appear. Where, When and Who help people find a condition. They do not mandate three sections, restrict ordering or imply a connector. A single rule may mix all three. Display frequency is a separate setting.

| Category | Kinds in the code | Authoring behavior |
| --- | --- | --- |
| Where | `where:url`, `domain`, `path`, `param`, `hash` under the same prefix | Compare a URL or part of it. Default comparison is Equals. Other comparisons include Not equals, Contains, Not contains, Starts with and Ends with. |
| Where | `where:tags` | Choose a page tag and its presence or absence. |
| When | `when:date` | Required start date, optional end, times, timezone, interval and repeat controls. Default timezone is the user's local time. |
| When | `when:app` | Identify an application object such as an element or cookie. Check existence, absence or a typed comparison. An element can use text or an attribute. |
| When | `when:action` | Choose a Whatfix user action. Special pairing rules apply. |
| When | `when:event` | Choose content and applicable event. Flows support start, step completion, step closure and end. Pop-ups offer close or skip. Survey selection has its own fields. |
| Who | `who:ent`, `who:user` | Enterprise or user attributes. The sample configuration has no available attributes. |
| Who | `who:roles`, `who:cohorts`, `who:lists` | Choose membership or non-membership and a target role, cohort or list. |

Use the active `CAT`, `defaults()` and `spec()` for the exact labels, options and dependent fields. The sample content, roles and actions are fixtures. An empty option pool is a real preview limitation.

## Interaction contract

### Creating and editing

- Dashboard starts with a three-column chooser. Studio starts a URL editor directly to save space. The condition dropdown can change the type.
- The compact row text opens the editor. Its right edge reads **three dots, then Delete**. Both buttons are outside the text button. Delete is an immediate, independent action with Undo. Keep the trash icon rightmost. Hide row actions during group selection.
- The three-dot menu uses an up arrow for **Add condition above**, a down arrow for **Add condition below** and overlapping squares for **Duplicate condition**. No delete item appears in that menu. Duplication is omitted for an untyped condition or an action already at the two-action limit.
- The menu opens near its trigger, flips above when needed and supports arrow navigation and Escape. Its first item receives focus. Native popover dismissal handles outside clicks. Resize and page scroll close it.
- Keep the bottom **Add condition** as a quick root-level append. A row menu targets a specific location. An unfinished, untyped chooser prevents another insertion. Canceling a newly added empty chooser restores the pre-insertion snapshot. Once a type has been chosen, deletion follows the normal delete path.
- Clicking outside commits the current editing session for the summary and history. This is distinct from saving the whole preview. Incomplete conditions stay visible with a short prompt.

### Dropdown hierarchy

The initial Dashboard chooser already has category icons. The searchable condition dropdown reuses the map pin for Where, clock for When and user for Who. Headings have a short horizontal rule and no selection behavior. They must never consume a keyboard selection index.

`upgradeFields()` hides the backing select and adds a trigger. `showList()` builds a listbox from the original options. More than eight options enable search. Matching includes the category label and option text. Selecting dispatches a change on the backing select. Keep disabled options out of the allowed keyboard indices. Arrow keys, Home, End, Enter and Escape are handled by the list. Use `tabler` here. The alias `I` belongs to the local rule renderer.

## Boolean model

A condition is a leaf. A group is an ordered list of leaves or child groups. Explicit groups resolve first. At each level, AND binds more tightly than OR. Read consecutive AND terms together, then join those runs with OR. The first item has no incoming connector.

| Expression | Meaning |
| --- | --- |
| A AND B OR C | Either A and B are true together, or C alone is enough. |
| A AND (B OR C) | A is always required. Either B or C must also be true. |
| (A OR B) AND (C OR D) | At least one condition must match on each side. |

For example, let A mean the billing page, B mean Admin and C mean Manager. With A false and C true, the first expression matches and the second does not. This is the fastest regression case for unintended audience expansion.

### State example

The following abbreviated tree represents the billing page and either role.

```json
{
  "id": "z1",
  "op": "AND",
  "c": [
    {"id": "l2", "kind": "where:path", "v": {"op": "Starts with", "val": "/billing"}, "sim": true},
    {"id": "z3", "pre": "AND", "op": "OR", "c": [
      {"id": "l4", "kind": "who:roles", "v": {"op": "Belongs to", "role": "Admin"}, "sim": true},
      {"id": "l5", "pre": "OR", "kind": "who:roles", "v": {"op": "Belongs to", "role": "Manager"}, "sim": true}
    ]}
  ]
}
```

- `root` is the live tree. `S.nd.tree` tracks the tree used by the current experience. `sync()` rebuilds the ID index and the group projection used by existing field helpers. Do not rebuild nesting from that flattened projection.
- `g.op` is the fallback connector. `join(g,i)` reads the incoming `pre` of item i or falls back to the group operator. A subgroup's `pre` joins it to its parent siblings. Its own `op` governs children. A leaf's `v.op` is a field comparison, independent of Boolean logic.
- `walk()` enumerates groups. `leaves()` recursively collects conditions. IDs must remain unique across the whole tree. Preserve typed values and arrays when copying. `sim` is prototype state, not proof of an actual match.

### Grouping, simplification and removal

1. A connector can be switched independently unless locked. With mixed operators, the interface explains precedence.
2. The visible **Group** control works on adjacent items within one level containing at least three items. A child group can be one item. It cannot wrap the entire level or split a locked action pair.
3. **Grouping can change the operator.** `pairOp()` flips the pair's connector if every existing neighboring boundary uses that same connector. Otherwise it retains it. Grouping B and C in A AND B AND C therefore yields A AND (B OR C). Grouping B and C in A AND B OR C also yields A AND (B OR C), retaining the OR. The button's accessible description explains the choice.
4. Ungroup promotes children in place and preserves the former group's incoming connector on the first child. Precedence applies again. Ungrouping can change the result. Undo is the recovery path.
5. `clean()` removes empty groups and promotes only children. `trimRoot()` removes redundant root wrappers. `normalize()` flattens uniform unlocked groups only when the adjoining connectors at their local boundaries agree. A distant OR alone need not preserve an AND box. `simplify()` runs these steps and syncs indexes.

### Insert and duplicate

For a normal row, locate the immediate parent by identity. Above uses the row index and below uses index plus one. Insert inside that parent even at its first or last row. Do not move unrelated rows.

| Operation | Result before editing the new values |
| --- | --- |
| Insert X above B in A OR B AND C | A OR X OR B AND C |
| Insert X below B in A OR B AND C | A OR B AND X AND C |
| Insert X below B in A AND (B OR C) | A AND (B OR X OR C) |
| Insert X above the only A | X AND A |
| Duplicate B in A AND B OR C | A AND B AND B′ OR C |

In a middle gap reuse the connector entering the following item. At the edges use the nearest internal connector. For a single sibling default to AND. When prepending, put the connector on the old first item. A duplicate goes immediately below its source with a new ID and deep-copied values. If the source has an incoming AND, duplicate with AND to avoid turning that condition into an independent OR alternative. Open the copy for immediate editing. The handler calls `sync()` after insertion. Avoid simplifying away an unfinished editing location.

### Special case for user actions

- Count `when:action` leaves globally. At most two are permitted. A second must share the first action's immediate group. Other groups show a restriction through `actWhy()`.
- Two actions are alternatives. A two-item group becomes OR. If other siblings exist, the handler creates an OR pair at the original action's location, preserves its incoming connector and orders the actions by their positions. Duplicating a single action uses this same path and restores copied values.
- Treat a locked pair as a unit. The menu says **Add condition above pair** or **Add condition below pair**. Insert outside the pair. If the pair was the root, create an AND parent around it. Do not insert between the actions, show a third action duplicate, or expose the locked OR as a switch.
- Deleting an action lets the remaining single child collapse normally. Check Undo after each structural operation. If a change violates the action constraint, the guarded structural handler restores the prior snapshot.

## Validation, summary and persistence

`spec()` declares the visible fields. A type change resets values to the new defaults. A parent-field change clears dependent fields, for example content type clears selected content, event and step. Switching data type clears incompatible comparison values. Typed input syncs without unnecessary redraws.

`missing()` returns the first applicable prompt. Required fields are trimmed. Empty option pools are reported. A date range needs a start date. An end time needs an end date. An end date before the start or an earlier same-day end time is invalid. Enabled intervals require both times and they must differ. Repetition needs a schedule and specific-weekday mode needs selected days. Application date comparisons also check range ordering.

`readingTree()` resolves the expression for display. `readRule()` drops incomplete leaves only from the explanation. `words()` turns values into readable clauses and escapes dynamic content. Two positive role conditions get special either/both phrasing. `beginEdit()` freezes the prior reading, so intermediate input does not make the summary jump. `finishEdit()` commits the reading. Dashboard and Studio track summary expansion separately. Respect reduced-motion preferences.

| Control | Scope |
| --- | --- |
| Undo | Up to 40 tree snapshots. Added rows capture the tree before insertion. Existing edits capture a changed session on completion. Frequency is separate. |
| When does the Pop-up stop appearing? | Defaults to one appearance. Choose a positive whole number or Unlimited. This does not add a Boolean condition. |
| Save | Finishes editing, opens the first incomplete condition on failure, checks the display limit, then checkpoints the tree and frequency in memory. |
| Discard | Restores the preview checkpoint including frequency. Successful Save and Discard clear edit state and undo history. |
| Reload or change scenario | Reinitializes preview data. Older saved-set local storage is separate from the active rule checkpoint. |

## Code navigation for the next agent

Search for these symbols rather than relying on line numbers. The single HTML contains earlier experiments, repeated function names and late CSS overrides.

| Area | Starting points |
| --- | --- |
| Active view | `st4view`, `inStudio`, `draw`, `#ndAcc`, `#nsAcc`. The same builder is moved between hosts and rendered using nd state. |
| Canvas | `lab()`, inner `body`, `bridge`, `chooser`, `.vrline`, `.vrmore`, `.vrdelete`. The final HTML template controls visual and keyboard order. |
| Overflow | `actions.className='rowActions'`, `actions.onclick`, `data-row`. The menu lives on the document body. Its indices 0, 1, 2 mean above, below, duplicate. Update that mapping if reordering items. |
| Structural handlers | Later `H.lab`, `H.del`, `H.setk`, `pairOp`, `sameEdges`, `groupLocked`. The earlier `H.dup` is not the active row-menu duplication path. |
| Forms | `CAT`, `spec`, `cardHTML`, `condDD`, `upgradeFields`, `showList`, `.choiceTitle`, `data-x4f`. |
| Summary and lifecycle | `session`, `past`, `checkpoint`, `rulePanel`, `signalReading`, `missing`, `previewMatch`. |
| Fixtures | `PRE`, `load`, `init`, `#preset`. Try flat, deep, billing and five. |

Watch the capture-phase click listeners. An outside click can finish an editor before the delegated handler runs. A redraw replaces row nodes. Resolve the current element again after mutations. Keep buttons keyboard accessible and SVGs decorative. Check both layouts before changing shared CSS.

## Regression checklist

Run these as manual acceptance tests in Chrome. They are expected outcomes, not a claim that every case has already been exercised.

- [ ] Start blank in Dashboard and Studio. Verify the chooser versus URL-first behavior. Change view without losing the tree.
- [ ] Check text, three dots, trash in that order. Verify tab order, independent click targets, Delete and Undo. No Delete item inside the menu.
- [ ] Open the menu near the viewport bottom. Check icons, keyboard navigation, Escape, outside click and narrow Studio positioning.
- [ ] Search the condition list by category and by option. Check headings, dividers and disabled choices. Select by keyboard.
- [ ] Insert above first, below last, between mixed operators and inside Nested roles. Cancel an empty chooser and compare the original tree.
- [ ] Duplicate a role and change only the copy. Duplicate a repeating date and change selected days. Confirm the original array is unchanged.
- [ ] Duplicate one action, try a third, insert on both sides of the pair, remove one action and Undo. Check a pair at the root and within another group.
- [ ] Group and ungroup using the billing example. Check the summary after switching AND and OR. Confirm pending edits do not rewrite the committed summary.
- [ ] Try an incomplete field, a reversed date range and zero appearances. Save a valid rule, change the tree and frequency, then Discard.
- [ ] Verify long values wrap inside nested Studio groups. Confirm controls remain visible and no horizontal scrolling is needed.

## Scope and verification

This is an interaction prototype. The sample pop-up is illustrative. There is no production audience evaluator, live application targeting, backend publishing or cross-session rule persistence. Do not infer shipped Whatfix behavior from sample data. Group-level duplication, contradiction detection, a live match tester and a new ungroup warning were discussed but are outside this revision.

The final button-order change was checked against the HTML source. Script parsing and focused logic tests covered nested insertion, Studio prepending, independent copied values and action pairing. The complete visual and keyboard checklist remains open.
