---
name: design-check
description: Use when designing, building, or reviewing any UI component, screen, or interaction. Enforces design THINKING before implementation — composition, visual weight, spatial relationships. Then loads the codified design system for execution. Prevents both generic-app drift AND mechanical box-checking.
---

<!--
TEMPLATE — Customize before use:
1. Replace `<DESIGN_SYSTEM_DOC>` with your project's codified design system file
   (e.g. `docs/design/DESIGN_SYSTEM.md`). This is the doc with motion configs, tokens,
   and recipes extracted from your production components.
2. Replace `<COMPONENT_TREE>` with the path(s) where your components live (e.g. `src/components/`).
3. Replace `<CHARACTER_OR_VOICE_DOC>` if your project has one (e.g. character bible) or remove that row.
4. Replace `<FIGMA_IMPORT_SKILL>` with the name of your Figma-import skill, or remove the
   "If a Figma source exists" line if you don't have one.
5. Update the "Known project ratios" contrast table with YOUR brand colors and their actual
   measured contrast ratios on YOUR background. The script computes the ratios; you fill the
   table after running it once per token.
6. Delete this comment block once customized.
-->

# Design Check — Think Like a Designer, Then Build Like One

## When to Use

**Before writing ANY visual code without a Figma source file.** This includes:
- Adding elements to existing components (highlights, dividers, badges, animations)
- Building net-new micro-components
- Creating celebration/feedback animations
- Tweaking layout, spacing, or interaction states
- Any button, card, modal, or decorative element

If a Figma source exists → use `<FIGMA_IMPORT_SKILL>` instead. This skill is for everything else.

---

## The Two Rules

**Rule 1: Design first, code second.** Steps 1-4 below happen BEFORE you write any JSX/CSS. If you catch yourself writing code before completing step 4, stop and back up.

**Rule 2: An icon is never the button.** Assets, icons, and images are ingredients — they go INSIDE a composition. The composition is: surface + layout + icon + text + interaction. Never make a raw asset the entire interaction surface.

---

## PHASE 1: DESIGN THINKING (before any code)

### Step 1: Understand the Role

Answer these three questions. Write them down.

1. **What's the interaction?** (e.g., "tap to start session", "swipe to dismiss", "select one of three")
2. **What's the priority?** Is this the primary action on screen? Secondary? Tertiary? This determines how much visual weight it gets.
3. **What else is on screen?** List the 3-4 most prominent elements. Your new element needs to live among them without fighting or disappearing.

**Visual weight hierarchy rule:** Primary action = 2nd most prominent thing on screen (after the main content). Secondary = noticeable but doesn't compete. Tertiary = discoverable but quiet.

### Step 2: Compose, Don't Decorate

**Separate the ingredients from the composition.**

An element has these parts:
- **Surface** — what is it sitting on? (card, pill, strip, circle, custom-shaped cutout)
- **Content** — what's inside? (icon + text, just text, just icon)
- **Layout** — how are the parts arranged? (icon left + text right, stacked, centered)
- **Interaction** — what happens on tap? (press down, highlight, scale, navigate)

**Write the composition before coding it.** Example:
- BAD: "An icon that's the button" (icon = button, no composition)
- GOOD: "A pill-shaped surface with the icon on the left and label text beside it, with a slight rotation to feel handmade" (surface + layout + character)

**Explore 2-3 compositions in words.** Pick the best, then build.

### Step 3: Spatial Check

Before writing code, evaluate your element IN CONTEXT of the screen:

- [ ] **Does it have breathing room?** At least 12px clear space from adjacent elements. If it's touching or overlapping something, it's crowded.
- [ ] **Does it match its priority?** If it's the primary CTA, is it actually the 2nd most prominent thing? Hold your hand over it — does the screen feel incomplete? (It should.) If the screen looks fine without it, it's too small/quiet.
- [ ] **Does it belong to a visual group?** Every element is "attached to" something — the scene, the nav, a card. If it's floating between two groups, it's in no-man's-land. Anchor it.
- [ ] **Is it a comfortable tap target?** Minimum 44x44px. Primary CTAs should be bigger — 52px+ height, full-width or at least 120px+ wide.

### Step 4: Physical Artifact

**"What real-world object does this resemble?"**

If you can name it (a tab, a stamp, a sticker, a card, a label), you're composing. If you can't — if it's just "a button" or "a styled div" — you're building generic app UI. Go back to Step 2.

This is a project-aesthetic question. Pick metaphors that fit your brand. If your project is utilitarian, "a labeled button" is a fine artifact. If your project has a distinct character, lean in.

---

## PHASE 2: BUILD WITH PATTERNS (now write code)

### Step 5: Load the Visual Vocabulary

**MANDATORY.** Read the codified design system:

```
Read <DESIGN_SYSTEM_DOC>
```

This contains every motion config, material recipe, interaction pattern, and token extracted from production components.

### Step 6: Find and Adapt the Closest Recipe

Match your task to a section of `<DESIGN_SYSTEM_DOC>`. Examples of common matches:

| Building this? | Likely section |
|---------------|---------------|
| Button | Interaction recipes → Button press |
| Selection state | Interaction recipes → Selection |
| Celebration / completion | Animation recipes → Celebration |
| Loading state | Animation recipes → Loading |
| Card / surface | Surface patterns → Card |
| Modal / dialog | Surface patterns → Modal |
| Bottom sheet | Surface patterns → Bottom sheet |
| Entrance animation | Motion recipes → Surface entrance |
| Decorative element | Material patterns |
| Chat bubble / chip | Component patterns → Chat bubble |

Copy the recipe code. Adapt colors, dimensions, content, timing. **Do NOT change** spring configs, shadow color family, material layer order, or tap scale hierarchy unless you're updating the system intentionally.

**If no recipe matches** → find the most similar existing component in `<COMPONENT_TREE>`, read it, adapt.

---

## PHASE 3: EVALUATE (before shipping)

### Step 7: Honest Evaluation

**Do NOT just check boxes.** Actually look at what you built in context.

**Composition check:**
- [ ] Does this look like a designed element or a raw asset with text on it?
- [ ] Is the icon an ingredient inside a surface, or is it the whole thing?
- [ ] Would a designer look at this and say "that works" or "that's lazy"?

**Spatial check (repeat from Step 3 — things shift during implementation):**
- [ ] Breathing room from adjacent elements?
- [ ] Visual weight matches its priority?
- [ ] Anchored to a group, not floating in no-man's-land?
- [ ] Comfortable tap target?

**Token check (project-specific — fill in your own):**
- [ ] Shadows use brand-appropriate color?
- [ ] Surfaces use brand-appropriate texture/material?
- [ ] Borders match brand voice (clean / hand-drawn / etc.)?
- [ ] Motion uses your project's spring/easing config?
- [ ] Font correct?
- [ ] Visual character is consistent with neighbors?

**If the composition check fails, the token check doesn't matter.** Correct tokens on a bad design is still a bad design. Go back to Step 2.

### Step 7b: WCAG Contrast Audit

**Run this check for any element containing text.** Use Python to calculate actual contrast ratios:

```python
python3 -c "
def srgb_to_linear(c):
    c = c / 255.0
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4

def luminance(hex_color):
    h = hex_color.lstrip('#')
    r, g, b = int(h[0:2], 16), int(h[2:4], 16), int(h[4:6], 16)
    return 0.2126 * srgb_to_linear(r) + 0.7152 * srgb_to_linear(g) + 0.0722 * srgb_to_linear(b)

def contrast(c1, c2):
    l1, l2 = luminance(c1), luminance(c2)
    if l1 < l2: l1, l2 = l2, l1
    return (l1 + 0.05) / (l2 + 0.05)

# Replace with your actual foreground/background pairs:
pairs = [('TEXT_COLOR', '#XXXXXX', 'BG_COLOR', '#YYYYYY')]
for name, fg, bg_name, bg in pairs:
    r = contrast(fg, bg)
    aa_n = 'PASS' if r >= 4.5 else 'FAIL'
    aa_l = 'PASS' if r >= 3.0 else 'FAIL'
    print(f'{name} on {bg_name}: {r:.2f}:1 — Normal: {aa_n}, Large: {aa_l}')
"
```

**WCAG AA requirements:**
- **4.5:1** — normal text (body, labels, timestamps, secondary details)
- **3.0:1** — large text (18px+ or 14px+ bold) and UI components/icons

**Known project ratios:** [Run the script once per token pair, then fill this table.]

| Token | Hex | Ratio (on background) | Use for |
|-------|-----|----------------------:|---------|
| `<TOKEN_NAME>` | `<HEX>` | `<RATIO>:1` | [body / large only / decorative only] |

**Rules:**
- [ ] All body text (< 18px) passes 4.5:1
- [ ] Secondary text that must be readable passes 4.5:1, OR is rendered at 18px+
- [ ] Faint/decorative tokens are NEVER used for text the user needs to read
- [ ] Placeholder text in inputs passes 4.5:1 — users need to read placeholders
- [ ] If a new color is introduced, run the Python check before shipping

**If a text element fails:** Don't just darken it arbitrarily. Either promote to the next token tier or increase the font size past 18px so it qualifies as large text.

### Step 8: Visual Verification (Playwright MCP)

**If a dev server is running**, use the Playwright MCP to actually SEE what you built:

1. Navigate to the page: `browser_navigate` → your dev URL
2. Take a screenshot: `browser_take_screenshot`
3. **Look at the full screen** — not just your element. Evaluate:
   - Where does your element sit relative to everything else?
   - Is the visual weight correct for its priority?
   - Does it blend into surroundings or stand out appropriately?
   - Is there breathing room from adjacent elements?
   - Does the eye flow naturally to it?
   - Is the color temperature consistent with the scene?
   - What are the proportions — icon to text to surface to screen?
4. **If something looks wrong, fix it before shipping.** Don't rationalize — if it looks off on screen, it IS off.

**If the dev server is NOT running**, ask the user to confirm visually before marking as done.

**The screenshot is not optional polish — it's how you catch the failures that token checks miss.**

### Step 9: One-Job-One-Surface

| Check | Max |
|-------|-----|
| Visible interactive elements | 3 |
| Questions asked of the user | 2 |
| Primary actions available | 2 |
| Color signals per card/row | 1 |

---

## Output Format

```
DESIGN CHECK: [what you built]

Composition: [surface] + [content layout] + [interaction]
  "This is a [physical object] because [reason]"
Priority: [primary/secondary/tertiary] — [is visual weight correct?]
Spatial: [breathing room? anchored? tap target size?]

Pattern source: [recipe from <DESIGN_SYSTEM_DOC>]
Token scan: PASS / FAIL
Composition scan: PASS / FAIL

Verdict: SHIP / REVISE [specific notes]
```

**The verdict is SHIP only if BOTH composition AND tokens pass.** Token-correct but compositionally wrong = REVISE.

---

## Common Claude Design Failures

| Failure | What a designer does instead |
|---------|------------------------------|
| Makes the icon the entire button | Uses icon as ingredient inside a surface (pill, card, strip) |
| Checks tokens, ignores composition | Evaluates the whole screen, not just the element |
| Ships first attempt without exploring | Sketches 2-3 compositions in words, picks best |
| Element floats between visual groups | Anchors it to a group (scene, nav, card) |
| Primary CTA has no visual weight | Makes it the 2nd most prominent thing on screen |
| Perfect symmetry everywhere | Adds slight rotation, offset, uneven radius (if brand allows) |
| Says "SHIP" because checklist passed | Actually asks "does this look good?" |

---

## Reference Documents

| Doc | What it provides |
|-----|-----------------|
| `<DESIGN_SYSTEM_DOC>` | **PRIMARY** — all visual patterns, recipes, tokens |
| `<CHARACTER_OR_VOICE_DOC>` | Voice/character (when text is involved) — optional |
