# SkillGap AI – Personal Learning and Skill Gap Detection System

A lightweight web app that detects a learner's skill gaps for a target job role and generates a personalized, prerequisite-ordered learning path.

## Features
- 6 target roles: Data Analyst, Frontend Developer, Backend Developer, ML Engineer, DevOps Engineer, UI/UX Designer
- Skill extraction from pasted resume or skills text using NLP keyword and synonym matching
- Manual skill selection to refine the profile
- Weighted role-readiness score
- Gap detection ranked by priority, ordered by prerequisites
- Learning path with free resources and estimated hours
- Progress tracker saved in the browser (localStorage)

## How it works
1. Each role has a skill map: skill, synonyms, importance weight (1-5), free learning resource, estimated hours.
2. Skill extraction: the input text is lowercased and matched against each skill's synonym list.
3. Gap detection: skills in the role map that the user does not have.
4. Readiness score = (sum of weights of skills owned) / (sum of all weights) x 100.
5. Learning path: gaps are listed in prerequisite order, labeled High / Medium / Low priority by weight.

## Tech stack
HTML, CSS, vanilla JavaScript (single file, no backend, no build step).

## Run locally
Open `index.html` in any browser.

## Deployment (GitHub Pages)
Settings → Pages → Deploy from branch → `main` / root.

## Future work
- Sentence embeddings for semantic skill matching
- LLM-generated personalized roadmaps
- Quiz-based skill assessment
- More roles and a larger skill dataset
