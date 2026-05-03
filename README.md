# Cheatsheet Maker Skills

A small shareable skill for making dense exam cheat sheets from lecture notes, slides, PDFs, past papers, and formulas.

It is designed for LaTeX/PDF cheat sheets with:

- ultra-small margins
- 2-column layout
- no title/header by default
- compact page numbers
- white/gray alternating tables
- grouped formula tables at the end
- optional 4-up print-ready PDF output

## Preview

<p align="center">
  <img src="examples/comp2432-cheatsheet-page.png" alt="COMP2432 cheat sheet page preview" width="430">
  <img src="examples/comp2432-cheatsheet-4up.png" alt="COMP2432 4-up cheat sheet preview" width="430">
</p>

Example PDFs:

- [COMP2432 cheatsheet](examples/comp2432-cheatsheet.pdf)
- [COMP2432 cheatsheet 4-up print version](examples/comp2432-cheatsheet-4up.pdf)

## Skill

The skill is here:

```text
exam-cheatsheet/SKILL.md
```

## Install

Use any one of these methods.

### Option 1: Clone this repo

```powershell
git clone https://github.com/wtw0212/cheatsheet-maker-skills.git
```

Then copy the skill folder.

Codex:

```powershell
Copy-Item -Recurse -Force .\cheatsheet-maker-skills\exam-cheatsheet "$env:USERPROFILE\.codex\skills\exam-cheatsheet"
```

Prompthub:

```powershell
Copy-Item -Recurse -Force .\cheatsheet-maker-skills\exam-cheatsheet "$env:APPDATA\prompthub\data\skills\exam-cheatsheet"
```

### Option 2: Download the skill file

Download [exam-cheatsheet/SKILL.md](exam-cheatsheet/SKILL.md), then place it inside a folder named `exam-cheatsheet` in your skills directory.

### Option 3: Ask AI to install it

Tell your AI assistant:

```text
Install this skill from GitHub:
https://github.com/wtw0212/cheatsheet-maker-skills/blob/main/exam-cheatsheet/SKILL.md

Create a skill folder named exam-cheatsheet and save the file as SKILL.md.
```

## Example Prompts

```text
[$exam-cheatsheet] create a cheatsheet for COMP2432. Max page is 32 pages.
```

```text
Create a LaTeX/PDF exam cheatsheet from these lecture PDFs. Put all formulas at the end, grouped by topic.
```

```text
Make the margin extremely small and also create a 4-up PDF for printing.
```

## Requirements

For PDF output, install a LaTeX engine such as XeLaTeX. The skill can still write `.tex` source when PDF compilation is not available.

## License

MIT
