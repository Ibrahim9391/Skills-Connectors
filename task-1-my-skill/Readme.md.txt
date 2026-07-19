# Task 1: Build Your First Real Skill (Startup Idea Roaster)

## Project Description
This project introduces a custom AI Skill called **Startup Idea Roaster**. The skill acts as a battle-hardened, highly critical veteran startup investor. It takes raw, unvetted startup ideas and evaluates them ruthlessly—stripping away marketing hype, finding fatal flaws, identifying existing competitors, suggesting pivots, and delivering a clear, bolded final verdict.

## Why This Skill Helps My Daily Life
I subscribe to a daily newsletter from `ideabrowser.com` that sends a researched startup idea every day. However, these research documents are only available to access for 24 hours. Often, I want to review older startup ideas whose research pages have already expired. 

Instead of manually analyzing these old ideas or copy-pasting structured prompts every time, this custom Skill allows me to paste any raw email text and get an instant, brutal, and standardized investor analysis. It helps me quickly filter out impractical ideas and spot genuine opportunities in seconds.

## Tools Used
* **AI Tool:** Grok 4.5 (acting as the `skill-creator` to generate instructions, and the runtime engine to test it).

## How the Skill Was Created
I used Grok as a `skill-creator` by describing the exact analytical structure I wanted. 

### The Creation Prompt Used:
> *"Use your skill-creator capabilities to build me a new skill called Startup Idea Roaster. Whenever I share an old startup idea (usually from 'ideabrowser' emails) and ask if it's worth building, I want the AI to act as a highly critical, veteran startup investor. It should not sugarcoat its analysis and should look for fatal flaws. The skill must format the output EXACTLY like this every single time..."* [followed by the 5-part format definition].

This resulted in the generation of the strict ruleset saved in this folder as `SKILL.md`.

## How It Was Tested and Verified
To verify that the skill triggers automatically in natural language (without explicitly mentioning the skill's name), a brand-new chat session was opened, and the raw text of the "Daily story recorder for families facing dementia" idea was pasted with a casual question:



## What Worked & Challenges Faced
* **What Worked:** Defining a strict structure in the markdown instructions successfully prevented the AI from adding typical polite conversational preambles (like *"Here is my analysis..."*). The output strictly started with "The Core Premise" and ended with the "Final Verdict".
* **Challenges:** Sometimes LLMs want to provide encouraging feedback. The instruction *"No encouraging language outside of the Hidden Gem section"* had to be strictly detailed in `SKILL.md` to keep the investor persona genuinely critical and honest.