# Prompting at Work: The Prompt Engineering Handbook for Non-Technical Professionals

**Read it online: https://raushan1107.github.io/prompt-engineering-handbook/**

A free, practical prompt engineering handbook for getting reliable, work-ready output from ChatGPT, Claude and Microsoft 365 Copilot. It covers the RTF, CO-STAR, Microsoft four-part and CRIT prompt frameworks, few-shot prompting, prompt chaining, premortems and verification, with hands-on labs and expected outputs.

Written by **Raushan Ranjan (MCT)**: [LinkedIn](https://www.linkedin.com/in/raushanranjan/) · [GitHub](https://github.com/raushan1107)

It is for people who run day-to-day work in operations, HR, finance, sales support, customer service, marketing and project delivery. No coding is needed.

## How the handbook is organised

| Part | What it holds |
| --- | --- |
| **I · Read** | Before You Begin, then four modules of explanation with diagrams, definitions, examples and a self-check |
| **II · Practise** | A workbook lab for each module. Every exercise gives the problem, the document, how to give it to the assistant (paste, upload or Copilot), the prompt, and the expected output |
| **III · Keep** | Concept map (expandable tree of every idea), prompt library, frameworks card, safe-use and verification card, thirty-day practice plan, glossary, references and facilitator notes |

The modules follow the path *Prompt Engineering Learning Path – Functional Roles*:

1. Foundations of Generative AI and the AI Assistant Landscape
2. Anatomy of an Effective Prompt (RTF, CO-STAR, Microsoft's four parts, CRIT)
3. Prompting Techniques, Patterns and Limitations
4. AI in Action: Everyday Use Cases and Capstone

Each module and its lab can be used on its own, so a trainer can cover any part of the path in any sitting.

## Run locally

No build step or package install is needed. Serve the folder with any static server so the copy buttons and downloads work:

```bash
cd prompt-engineering-functional-handbook
python -m http.server 8000      # or: npx serve .
```

Open <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a repository and copy all files in this folder to its root.
2. Commit and push to `main`.
3. In **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.

## Folder map

```text
.
├── index.html                   # home: map of the handbook
├── modules/                     # Part I · Read
│   ├── 00-before-you-begin.html
│   ├── 01-foundations.html
│   ├── 02-prompt-anatomy.html
│   ├── 03-techniques.html
│   └── 04-ai-in-action.html
├── labs/                        # Part II · Practise
│   ├── lab-01.html … lab-04.html
├── practice-files/              # fictional source documents used in the labs
├── practice-files.html
├── concept-map.html             # Part III · Keep: expandable concept tree
├── prompt-library.html
├── prompt-packs/                # copy-ready prompt text files
├── checklists/                  # printable frameworks card and safety card
├── glossary.html
├── references.html
├── facilitator-notes.html
├── sitemap.xml, robots.txt, llms.txt   # search and AI-crawler discovery
└── assets/
    ├── css/site.css
    ├── img/{og-card.png, favicon.svg}
    └── js/{site.js, prompts.js}
```

## Safety note

All practice data is fictional. When working on real tasks, use only approved tools and follow your organisation's policy. Never paste passwords, access keys, unnecessary personal data, employee records, unpublished financial results or confidential client and vendor terms into an unapproved AI service.

## Licence and citation

Cite as: Ranjan, R. (2026). *Prompting at Work: The Prompt Engineering Handbook for Non-Technical Professionals.* https://raushan1107.github.io/prompt-engineering-handbook/

Product names are trademarks of their owners. This handbook is not affiliated with Microsoft, OpenAI or Anthropic.
