# Helix I-beam mode (aka helix-dpc)

What if you could use Helix’s **select first, act second** editing with the same I-beam cursor you use in a text field? Keep the modes, motions, text objects and multiple selections. Put the cursor **between characters, in every mode**. When you press `Esc` after typing, the cursor stays exactly where you left it.

Here’s the trick: a motion can select the text the beam crosses. Move two characters to the right, then decide whether to delete what you crossed, type after it or flip the selection and type before it.

```text
             a|bcd
2l           a[bc]|d
             ├─ d              a|d
             ├─ iX<Esc>        abcX|d
             └─ Alt-; iX<Esc>  aX|bcd
```

`|` is the beam. Brackets mark highlighted text. The three branches start from the same selection. `Alt-;` flips which end holds the beam.

This is a Helix-based editing model, not a fourth mode or a cursor theme. It’s designed for a bar cursor in Normal, Select **and** Insert. Changing the cursor shape in stock Helix alone won’t give you these semantics.

## A cursor can select nothing

There are four places to put a beam in `abc`, including after the last character:

```text
|abc     a|bc     ab|c     abc|
```

A selection has two ends: the **anchor** and the **head**. The beam is always at the head. Only the text between the two ends is selected.

```text
a[bc]|d     forward:   anchor before b, head after c
a|[bc]d     backward:  anchor after c,  head before b
a|bcd       point:     both ends before b
```

The first two select the same text. `d` deletes `bc` in either case. What differs is where the next motion or insertion starts. `;` drops the highlight and leaves a point at the beam. A new document starts with a point at the beginning, even when it’s empty.

## What a motion leaves behind

In **Normal** mode, each motion makes a fresh selection. There are three useful cases:

| Intent | Examples | Result |
| --- | --- | --- |
| Travel through text | `h`, `l`, word and subword motions, find/till, line, paragraph and file boundaries | Select from the old head to the destination. |
| Reposition | `j`, `k`, go to a column or numbered line, jump back | Leave a point at the destination. |
| Pick a target | Search match, diagnostic, changed hunk, syntax node, text object, definition | Select the target itself, not the trip there. |

A count makes one longer motion. Two separate motions start afresh each time. Compare these three runs from `a|bcd`:

```text
2l       a[bc]|d     cross two characters in one motion
l l      ab[c]|d     only the second step remains selected
v l l    a[bc]|d     extend twice from the same anchor
```

For a directional target like a search match, a forward jump lands at its end and a backward jump at its start. A nondirectional jump such as go-to-definition puts the beam at the start of the returned range. An explicit text object normally selects forward.

### Select mode fixes the anchor

`v` from Normal starts a new selection **at the current beam**, dropping any old highlight. Motions now move just the head, even for vertical moves and jumps to matches. The selection shrinks to nothing at the anchor and reverses when you cross it. `Esc` returns to Normal with the result intact.

```text
start    a[bc]|d
v        abc|d
l        abc[d]|
h        abc|d
h        ab|[c]d
Esc      ab|[c]d
```

### Insert mode types at the beam

`i` and `a` do the same thing: collapse to the head and enter Insert. Neither replaces highlighted text. Use `c` to change the selection instead. Typing advances the point; `Esc` does not step back. Insert-mode navigation is intended to move the point without selecting.

Backspace removes one character to the left, Delete one to the right. At the corresponding document boundary they do nothing. With auto-pairing, typing `(` can produce `(|)`; paired Backspace removes both delimiters and leaves `|`.

## What happens when nothing is selected?

A point really is empty. There’s no invisible character in the selection. Commands that need an operand choose it according to what they work on:

- **Character operations** such as delete, change, yank, replace and case conversion use the exact highlight if there is one. At a point they take the character immediately **right** of the beam. At end of file there’s no such character, so they do nothing.
- **Line operations** such as indent and line comments use the lines touched by the selection, or the containing line at a point. Ending at the start of the next line doesn’t include that line.
- **Add surround** wraps the highlight, or inserts an empty pair around a point.
- **Lookups** such as character info and word objects look right. At `word| `, a word object finds no word; it doesn’t reach back for `word`. The same applies at a line break or end of file. Bracket matching is explicitly about adjacency: it checks right, then left.

```text
ab|cd     d  →  ab|d      delete the right-hand c
a[b]|cd   d  →  a|cd      delete the highlighted b
abcd|     d  →  abcd|     no character to the right
```

### Paste follows the beam, too

`p` and `P` both insert at the head. They don’t replace the selection. In Normal mode the pasted text becomes the new selection, keeping the old direction. A point counts as forward. For a register containing `X`:

```text
a[bc]|d   p  →  abc[X]|d
a|[bc]d   p  →  a|[X]bcd
ab|cd     P  →  ab[X]|cd
```

Linewise paste is the exception: if a register entry ends in a line ending, paste at the **start of the line containing the beam**. Both keys use that same line. In Insert mode, pasting ordinary text leaves a point after it.

## Boundaries that matter

**Characters.** One step crosses one extended grapheme cluster. A base letter plus combining accent, a joined emoji, a wide character and a tab each take one step, regardless of bytes or screen width. A CRLF line ending also takes one step.

**Lines.** Line end is the position just before the newline. From there, `l` selects the newline and `d` can join the lines by deleting it. Selecting a whole line includes its line ending if present. An unterminated final line ends at the real end of file. There’s no extra character to select there.

**Mouse.** Click to place a point, Alt-click to add one, or drag to select from the press edge to the release edge. A backward drag puts the beam on the left. In Select mode, clicking extends the primary selection. Clicking inside a wide glyph or tab maps to its left edge.

**Multiple selections.** Each beam follows the same rules. Edits are calculated against the same original text and applied together. For example, changing two matches with `cX<Esc>` works in either direction:

```text
[red]| + |[red]   →   X| + X|
```

## Exact range rules

For people implementing the model or comparing it with another editor:

- Store `(anchor, head)` as positions from zero through the document length. The selected interval is `[min(anchor, head), max(anchor, head))`. The upper bound is excluded. Highlight only that interval, never an extra cell for the cursor.
- Internal offsets count Unicode scalar values. Snap a point inside a grapheme to its preceding boundary. Expand a nonempty range outward to whole graphemes, preserving direction. External ranges, including language-server results, use the same half-open semantics after encoding conversion. Reject out-of-bounds offsets.
- When tracking an existing selection through an edit, insertion at a point moves it after the insertion. Insertion at either boundary of a nonempty selection stays outside it; insertion strictly inside joins it. Deletion brings positions in the deleted span to its start. Replacing an entire selection maps it to the replacement. Commands such as paste can explicitly choose a new selection.
- Map all endpoints through the edit first, then align to graphemes in the new text, then merge collisions. Grapheme boundaries take precedence: an accent added just after a selected letter can become part of the highlight.
- Keep ranges sorted, with one primary. Adjacent nonempty ranges stay separate. Duplicate points coalesce. A point overlaps a range at its lower edge or inside it, but not at its upper edge.
- Merge overlaps by taking the union. If the primary participates, the union stays primary and takes its direction. Otherwise use the direction of the leftmost range, breaking ties by widest range, then forward.

The practical payoff is that you can always answer two different questions by looking at the editor: **Where will I type?** At the beam. **What will I change?** The highlight, or the character to the right if there’s no highlight.
