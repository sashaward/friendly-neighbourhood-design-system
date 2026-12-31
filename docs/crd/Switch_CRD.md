---
id: switch
name: Switch
version: 0.1.2
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/TjFPRIb9xDzP8Q7V6x9zfK/CRD-DS-workflow-starter--SW-Copy-?node-id=2009-78
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-31
---

# CRD: Switch

---

# 1 · Requirements

## Purpose

Lets someone turn a single setting on or off, with the change applying straight away. Its job is
to make the current value obvious at a glance, especially for settings with consequences, like
freezing a card.

## Scope

**In scope:**

* An on/off control, with an optional label, for a setting that applies as soon as it changes

**Out of scope:**

* A choice submitted later with a form: Checkbox
* A mixed or partial value, like select all: Checkbox
* A settings row with its own background and padding: a list item (not yet in the system)

## Anatomy

1. **Track**: the pill the thumb travels along. Its colour shows the value
2. **Thumb**: the part that slides along the track
3. **Track glyph**: the glyph in the track that shows the value
4. **Label** (optional): the text before the track

## Functional requirements

* F1: A switch has two values, on and off, and no mixed value
* F2: The label is optional
* F3: When shown, the label comes before the track
* F4: The label takes the width the track doesn't, so the track sits at the end of the switch
* [open] F5: A long label wraps, with the track level with its first line
* F6: The thumb sits at the start of the track when off and at the end when on
* F7: The track glyph is the on icon when on and the off icon when off
* F8: The track glyph sits on the side of the track away from the thumb
* F9: The track glyph can't be swapped or hidden

## States

* S1: Each value has default, pressed, focus and disabled states, and no others

## Behaviour

* B1: A tap anywhere on the switch, label included, toggles the value
* B2: The value changes on tap, without waiting for the consumer to confirm the change
* [review] B3: When the value changes, the thumb slides along the track, the track changes colour
  and the track glyph swaps
* B4: Under reduced motion, the thumb, track and track glyph change to the new value with no
  transition
* B5: A value set by the consumer, such as a revert after a failed change, changes the same way
  as a tap (B3, B4)

## Content

The switch owns no copy.

## Accessibility

* A1: The switch exposes the switch role, not the checkbox role, with its state as on or off
* A2: The track glyph is decorative and hidden from assistive technology
* A3: Focus stays on the switch when the consumer reverts its value
* A4: The consumer's error message announces a failed change; the switch announces nothing itself

## Integration

**Composition rules:** none.

**Children:** the on and off icons, from the Icons page.

**Used in:** nothing yet.

## Ruled out

* Use in a form submitted later: the person can't tell whether the change applied
* A mixed value: a switch is binary; partial selection is Checkbox's job
* Hover state, unlike the Checkbox example: touch-first platforms, where a pointer is rare
* Error state, unlike the Checkbox example: a switch applies at once and reverts on failure, so
  there's no invalid value to show
* A pending state on the thumb: adds a state, tokens and motion for a case flipping at once and
  reverting on failure covers (B2, B5)
* Check and close icons on the thumb: the I and O glyphs are already familiar from iOS's on/off
  labels
* Track glyphs drawn inside the switch: icons are always instances from the Icons page
* Swappable track glyphs: the glyph would carry the setting's meaning instead of the value
* A second size: no evidenced need, and the track glyph would get too small to read
* The concept's exact sizes: off the token scale by 2px, which isn't a reason for new values
* The concept's light grey off track: fails 3:1 against the page
* An outlined off track, like Checkbox's unchecked box: loses the concept's filled look
* Contrasting glyph ink: the glyphs stay quiet, because thumb position is the cue
* Label after the track, as in the Checkbox example: looks wrong beside native settings rows on
  iOS and Android
* A track-and-thumb-only switch with the row owning the label: needs a parent component that
  doesn't exist yet
* A row background and padding owned by Switch: doubles up inside cards and lists (atom versus
  consumer)
* A label that doesn't toggle: a much smaller target, unlike both platforms' settings rows
* Cross-fade under reduced motion: a jump is the least motion, and the consumer's error message
  makes a revert noticeable
* `checked` and `unchecked` as value names: odd for a switch; people and screen readers say on
  and off
* A separate token set for Switch: controls share one set

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

* Dragging the thumb is allowed where the platform's native switch supports it, never required
  (B1).

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| value | Variant | off | off, on | |
| state | Variant | default | default, pressed, focus, disabled | |
| Label | Text | Switch label | | |
| Show label | Boolean | true | | Off: set the instance to hug its width, so the track doesn't sit at the end of an empty row (F2, F4) |

## Design decisions

* 2026-12-31: A switch applies its change straight away (Scope): people can see it took effect,
  and it keeps the Switch and Checkbox choice unambiguous.
* 2026-12-31: Track glyphs (F7, F8) are a quiet extra, below 3:1 on purpose: thumb position is the
  cue besides colour, and the glyphs stay decorative (A2).
* 2026-12-31: The on and off glyphs are new icons on the Icons page (F7), not artwork drawn in the
  switch: icons are always instances.
* 2026-12-31: Label before the track (F3), overruling the Checkbox example's control-first
  layout: it matches iOS and Android settings rows, and the two controls do different jobs.
* 2026-12-31: The switch flips before the change is confirmed (B2): it feels instant and needs no
  pending state.
* 2026-12-31: Values are on and off, binding the control set's checked and unchecked tokens
  respectively: on and off is how people and screen readers describe a switch.
* 2026-12-31: New thumb tokens go in the Component tier, in the shared control set: Switch is a
  control (token conventions § Which tier, step 2).
* 2026-12-31: The off track, thumb and glyph get their own tokens, named with the part before the
  element (track-background, thumb-background, glyph-ink): Checkbox's unchecked background and
  checked ink mean a white box and a white tick, so the switch can't share them.
* 2026-12-31: The off track is a grey that passes 3:1 against the page in both themes, darker than
  the concept: the concept's grey failed.
* 2026-12-31: Sizes sit on the token scale, a little smaller than the concept: no off-scale values.
* 2026-12-31: The glyph icons are icon/on and icon/off: short, and named for what they mean.
* 2026-12-31: Category `forms`: it collects an on/off value, beside Checkbox.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* An on/off setting that applies straight away, like freezing a card

**When not to use:**

* A choice in a form that's submitted later: use Checkbox, so nobody wonders whether it applied

**Patterns:**

**Content:**

## Gotchas

* The switch flips before the change is confirmed. If the change fails, set the value back and
  show an error message, or the switch shows a setting that never happened (B2, B5, A4).
