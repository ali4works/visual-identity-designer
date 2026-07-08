# Visual Identity Designer — Claude Skill

A [Claude Skill](https://docs.claude.com) that builds a professional, precise **visual identity** (brand identity) for a project, startup, or business — logo direction, color system, typography, and application mockups — through a structured 9-stage agency workflow.

Unlike generic "make me a logo" prompts, this skill **refuses to design before it interrogates**. It runs a mandatory grilling/interrogation phase to extract real strategic answers (audience, positioning, personality, constraints) before producing a single visual — because a vague brief produces a generic, wrong identity.

## What it produces

The final output is **two polished, professional documents**, not just a chat summary:

1. **Brand Identity Guide** (دليل الهوية البصرية) — the strategic/narrative document: brand story, personality, logo rationale and usage rules, color palette, typography, imagery style, and application gallery.
2. **Design Language System** (نظام لغة التصميم) — the technical, implementation-facing companion: color tokens, typography scale, spacing/grid system, component guidance, and light/dark mode variants.

Both are generated as formatted `.docx` files, in the language you choose (Arabic, English, or bilingual).

## Workflow

| Stage | What happens |
|---|---|
| 1. Intake | Captures the project idea/brief and asks which language the final documents should be in |
| 2. Grilling Phase | Mandatory, structured interrogation — audience, competitors, personality, constraints, decision authority |
| 3. Strategy Synthesis | A short positioning summary that becomes the north star for every visual decision |
| 4. Moodboard Direction | Visual reference direction tied to the strategy |
| 5. Logo Concept | 2-3 distinct logo directions with rationale |
| 6. Color System | Primary/secondary/neutral palette with strategic rationale |
| 7. Typography System | Heading/body/accent pairing, with Arabic/Latin harmony if bilingual |
| 8. Applications | Realistic mockups (app icon, business card, packaging, social, etc.) |
| 9. Final Deliverables | The two polished documents described above |

## Installation

Download `SKILL.md` into a folder named `visual-identity-designer` inside your Claude Skills directory.

**One command (macOS/Linux):**
```bash
mkdir -p visual-identity-designer && curl -o visual-identity-designer/SKILL.md https://raw.githubusercontent.com/ali4works/visual-identity-designer/main/SKILL.md
```

**One command (Windows PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path visual-identity-designer | Out-Null; iwr https://raw.githubusercontent.com/ali4works/visual-identity-designer/main/SKILL.md -OutFile visual-identity-designer/SKILL.md
```

Then place the `visual-identity-designer` folder wherever your Claude setup loads skills from (e.g. your Claude Skills / project skills directory), and it will trigger automatically whenever you describe a project and ask for a visual/brand identity.

## Usage

Just attach or describe your project idea and ask for a "visual identity", "brand identity", "logo", or "branding" — the skill takes over from there, asks its questions, and builds out the full workflow above.

## License

No license file is included yet — all rights reserved by default. Add an [MIT](https://choosealicense.com/licenses/mit/) or other open-source license if you want others to freely reuse and modify this skill.
