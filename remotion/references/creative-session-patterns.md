# Creative Session Patterns: Lessons from JonnyBurger's Remotion Animation Session

Source: https://gist.github.com/JonnyBurger/5b801182176f1b76447901fbeb5a84ac

## Session Overview

Jonny Burger (creator of Remotion) used Claude Code to build a professional 8-second animation featuring:
- macOS-style terminal with typewriter animation
- ASCII art logo reveal
- 3D transforms with spring physics
- Flip transition and logo sequence

**Session stats:** ~35 tool calls, 6 files created, 25+ refinement cycles, 817KB final video

---

## Prompting Patterns

### Initial Prompt: Set Full Context

```
"we are creating a remotion animation for a new command 'npx skills add
remotion-dev/remotion'. first start out by making a new composition,
1280x1000px of a macos terminal window-like console that has an empty
prompt in it. light theme"
```

**Structure:**
1. State the goal ("creating a remotion animation")
2. Specify exact dimensions (1280x1000px)
3. Describe visual style (macOS terminal, light theme)
4. Start with simple first step

### Follow-up Prompts: Short and Directive

**Single changes:**
```
"height of 700"
"make the plus a bit darker"
"make it the color #f8fafc"
```

**Compound when related:**
```
"make the composition only 8 seconds long. make the sequence holding
the terminal a bit bigger using a scale transform"
```

**With specific values:**
```
"stagger the lines, make one appear every 50ms"
"use an easing out curve and it half a second long"
"only do 10 to -10" (rotation degrees)
```

### Behavior Over Implementation

**Good - specifies behavior:**
```
"make the terminal jump in from the bottom using a fast spring
animation, but no bounce"
```
Claude chooses: `damping: 200, stiffness: 100`

**Good - specifies outcome:**
```
"add a scale animation to the text, use an easing out curve"
```
Claude implements: `Easing.out(Easing.cubic)`

### Let Claude Discover Context

```
"run the command 'npx skills install remotion-dev/skills' yourself.
look at the output and add the beginning of the output as terminal content"
```

Claude runs command → sees ASCII art → incorporates authentically

---

## Iteration Workflow

### Rapid Feedback Cycle

```
Request → Claude implements → User views result → Adjust
```

Never more than 1-2 changes before checking.

### Progressive Refinement

| Property | Progression |
|----------|-------------|
| Font size | `text-sm` → `text-2xl` → `text-4xl` |
| Height | 1000 → 400 → 500 → 700 |
| Scale | 1.1→1.15 → 1.05→1.1 → 0.9→1.0 |
| Rotation | 20→-20 → 10→-10 |

### Pivoting Mid-Stream

```
"ok, new idea! instead of pushing the terminal down, flip the terminal
towards the camera by rotating the X axis. this might need a perspective
on the parent and the transform origin needs to be at the bottom"
```

- Changes direction confidently
- Shares technical intuition
- Lets Claude implement details

---

## Architecture Guidance

### Explicit Refactoring Requests

```
"make the terminal content a separate component in a new file"
"refactor [cursor] into it's own component in it's own file"
"add the transform to the sequence, not the terminal itself"
```

### Layering Instructions

```
"the logocombo should be behind the terminal"
"wrap it in another sequence to make it easier"
```

### Separation of Concerns

Session created 6 files with clear responsibilities:
- `MacTerminal.tsx` - Terminal chrome/shell
- `TerminalContent.tsx` - Typewriter + output logic
- `Cursor.tsx` - Blinking cursor component
- `LogoCombo.tsx` - Logo sequence with text
- `Master.tsx` - Composition orchestration
- `Root.tsx` - Remotion registration

---

## Session Structure

```
1. Initial scaffold      → Terminal component + composition
2. Visual refinements    → Sizes, colors, margins
3. Animation layer       → Typewriter, cursor blink
4. Component extraction  → TerminalContent, Cursor
5. Composition orchestra → Master, sequences
6. Complex animations    → Spring, 3D transforms, flip
7. Polish               → Timing, easing, final values
8. Render               → Output video
```

---

## What Made This Productive

| Factor | Example |
|--------|---------|
| Domain expertise shared | User knows Remotion patterns (Sequence vs Series) |
| Immediate visual feedback | Remotion Studio at localhost:3000 |
| Small incremental changes | Never >2-3 adjustments per message |
| Specific numeric values | "60px", "50ms", "0.9 to 1", "#f8fafc" |
| Clear acceptance signals | "nice!", "boom! this is awesome!" |
| No ambiguity | Never "make it better", always "make it 60px bolder" |

---

## Anti-Patterns Avoided

- ❌ Long multi-paragraph requirements
- ❌ Vague aesthetic requests ("make it pop", "make it look better")
- ❌ Batching many unrelated changes
- ❌ Asking Claude to "figure out" visual design
- ❌ Over-explaining the "why" behind each change
- ❌ Waiting until end to test

---

## Key Interaction Examples

### Combining Behavior + Architecture

```
"keep the cursor in the end, and refactor it into it's own component"
```

### Giving Starting Values

```
"add a 3d rotation to the terminal. like 20 degree of x and y rotation"
```
Expects iteration from this baseline.

### Sharing Technical Intuition

```
"this might need a perspective on the parent and the transform origin
needs to be at the bottom. maybe wrap it in another sequence"
```
User shares domain knowledge, Claude implements.

### Rapid Value Adjustments

```
User: "make the scale transform a bit 0.05 less"
Claude: Changed [1.1, 1.15] to [1.05, 1.1]

User: "actually, we should decrease the scale more, to only 0.9 and it goes to 1"
Claude: Changed to [0.9, 1]
```

---

## Applicable Domains

These patterns work well for:
- UI/animation development with hot reload
- CSS/styling iterations
- Data visualization tuning
- Game development tweaking
- Any visual work with immediate feedback

Less applicable for:
- Backend logic (no visual feedback)
- Complex algorithm design (needs more upfront planning)
- Large refactors (needs architectural discussion first)
