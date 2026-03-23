# 30 Days to Better — Claude Code Project

This is the website project for **30daystobetter.com**.

## How to Use Me

Every time you start a session in this folder, I will automatically load the brand system and be ready to build pages. Just tell me what you need:

**Examples of things you can say:**
- "Build the homepage"
- "Build a landing page for my mental health ebook. The Gumroad link is [URL]. The ebook is called [title]."
- "Build a consulting page for my marketing services"
- "Write a blog post about [topic] and save it as a page"
- "Update the hero headline on the homepage to say [new text]"
- "Add a new section to the homepage about [topic]"

## Skill File
Always read and follow: `./SKILL.md` before generating any page.

## Project Folder Structure
```
30daystobetter/
├── CLAUDE.md           ← you are here
├── SKILL.md            ← brand + build instructions
├── index.html          ← homepage
├── assets/
│   ├── logo.png        ← place your logo here
│   └── images/         ← place your photos here
├── consulting/
│   └── index.html
├── mental-health/
│   └── index.html
└── blog/
    └── [post-slug]/
        └── index.html
```

## Important Rules
- Always follow the brand voice, palette, and typography in SKILL.md
- Every page must be a single self-contained HTML file
- Every page must be fully mobile responsive
- Every page must include scroll-triggered animations
- Never use generic templates — every page should feel distinctly "30 Days to Better"
- After generating a file, remind the user to run: `git add . && git commit -m "message" && git push`
