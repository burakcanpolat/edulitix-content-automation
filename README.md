<div align="center">

# Edulitix Content Pipeline

**Fully autonomous content production and multi-channel distribution system for a German AI consulting company.**

Built for Edulitix (edulitix.de). Solo project, 2 months.

*Source code is proprietary. This repository documents the architecture and outcomes.*

<br/>

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Anthropic](https://img.shields.io/badge/Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![DataForSEO](https://img.shields.io/badge/DataForSEO-0A66C2?style=for-the-badge&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)
![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)

<br/>

![Articles](https://img.shields.io/badge/Output-~16_Articles%2Fmonth-brightgreen?style=for-the-badge)
![Workflows](https://img.shields.io/badge/Workflows-5_Pipelines-blue?style=for-the-badge)
![Nodes](https://img.shields.io/badge/Total_Nodes-~225-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Delivered-success?style=for-the-badge)

</div>

---

<details>
<summary><kbd>Table of Contents</kbd></summary>

- [Context](#context)
- [Results](#results)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Key Decisions](#key-decisions)
- [My Role](#my-role)

</details>

## Context

Edulitix is a German AI consulting and training company that helps small and mid-sized businesses (the "Mittelstand") adopt AI strategies. They needed a steady stream of SEO-optimized German content across their blog, Instagram, and LinkedIn, but producing even a few articles per month was eating up significant time. Research, writing, formatting, publishing, and then repurposing each article into social media posts was a multi-day process per piece.

The goal was to build a system that could handle the entire pipeline autonomously: from identifying which topics to write about, through producing polished long-form articles, to generating and posting social media carousels. Not a single tool, but a connected chain where each stage feeds the next.

## Results

| Metric | Before | After |
|:-------|:------:|:-----:|
| **Articles per month** | 2-3 (manual) | ~16 (automated) |
| **Research to publish** | Multi-day process | Single pipeline run |
| **Social media per article** | Manual repurposing | Auto-generated carousels |
| **Channels covered** | Blog only | Blog + Instagram + LinkedIn |

## How It Works

The system runs as five n8n workflows (~225 nodes total, 48 JavaScript code nodes) connected to 11 external APIs. Each stage operates independently but passes structured data to the next.

- **Keyword research.** Stage 01 queries five DataForSEO endpoints (Related Keywords, Keyword Ideas, Suggested Keywords, Autocomplete, Subtopics), scores every result with a Low Hanging Fruit formula, pulls YouTube trends, and writes everything to Google Sheets.
- **Content calendar.** Stage 01b takes the research data, calculates remaining publishing days in the month, and uses a Claude Sonnet agent with Exa AI web search to produce a monthly content calendar. Weekly summaries go to Telegram for client review.
- **Article writing.** Stage 02 runs a six-agent pipeline. A Researcher agent scrapes and analyzes top-ranking competitor articles using Firecrawl and Exa. An Outline Writer plans the structure using a "Systemische Schreibhaltung" framework (a writing methodology rooted in German systems theory that avoids typical AI writing patterns). A Main Body Writer produces the core content. An Einleitende Synthese agent writes a narrative synthesis (replacing traditional bullet-point takeaways). Intro and Conclusion agents handle their respective sections. A word budget calculator enforces strict per-section word counts based on target reading time. The assembled article gets converted to Markdown, HTML, and Google Docs, then published to Wix via their Blog API.
- **Social media.** Stage 03 transforms each published article into a 4-slide carousel. A Claude Opus agent extracts key insights and writes platform-specific captions (conversational for Instagram, formal for LinkedIn). A visual prompt agent generates image descriptions across 36 possible combinations of 6 color palettes and 6 layout styles. Google Gemini renders the images. The pipeline then uploads to Instagram via the Graph API and LinkedIn via the Document API.
- **Quick publisher.** Stage 04 provides a fast path for raw text that skips the research stage, running it through a formatter agent and straight into the article assembly and social media posting flow.

## Architecture

```mermaid
flowchart LR
    subgraph Research
        A[DataForSEO<br/>5 endpoints] --> B[LHF Scoring<br/>+ YouTube Trends]
    end

    subgraph Planning
        B --> C[Claude Sonnet<br/>Content Calendar]
        C --> D[Telegram<br/>Weekly Reports]
    end

    subgraph Writing
        C --> E[6-Agent Pipeline<br/>Research + Outline +<br/>Body + Synthesis +<br/>Intro + Conclusion]
        E --> F[Article Assembly<br/>MD + HTML + Docs]
    end

    subgraph Publishing
        F --> G[Wix Blog API]
        G --> H[Claude Opus<br/>Carousel Generator]
        H --> I[Gemini<br/>Image Generation]
        I --> J[Instagram +<br/>LinkedIn]
    end
```

## Tech Stack

- [**n8n**](https://n8n.io) (~225 nodes, 48 JS code nodes) - workflow orchestration, data transformation, API routing
- [**Claude Opus**](https://anthropic.com) - carousel content generation (complex creative writing)
- [**Claude Sonnet**](https://anthropic.com) - research agent, main body writing, content calendar
- [**Claude Haiku**](https://anthropic.com) - outline, intro, conclusion, narrative synthesis
- [**Google Gemini 2.5 Flash**](https://deepmind.google/technologies/gemini/) - blog visuals and carousel slide image generation
- [**DataForSEO**](https://dataforseo.com) - keyword research, SERP analysis (5 endpoints)
- [**Firecrawl**](https://firecrawl.dev) - web scraping for competitive content analysis
- [**Exa AI**](https://exa.ai) - web search for research agent and content calendar
- [**Wix Blog API v3**](https://dev.wix.com) - article publishing with rich HTML
- [**Instagram Graph API**](https://developers.facebook.com) - carousel posting via imgBB image hosting
- [**LinkedIn Document API**](https://learn.microsoft.com/en-us/linkedin/) - document-style carousel posting
- [**Telegram Bot API**](https://core.telegram.org/bots/api) - workflow triggers and notification delivery
- [**Google Workspace**](https://workspace.google.com) - Sheets (data storage, config), Docs (article export), Drive (image storage)

## Key Decisions

<details>
<summary><strong>Six specialized agents instead of one general writer</strong></summary>
<br/>

A single prompt producing a full article consistently failed at two things: maintaining consistent quality across sections, and hitting word count targets. Splitting into six agents (Researcher, Outline, Main Body, Synthesis, Intro, Conclusion) solved both. Each agent gets a narrow task, a dedicated prompt, and specific word budget constraints. The Researcher scrapes and analyzes real competitor content before any writing begins, so the article is grounded in what actually ranks. The tradeoff is higher latency and token cost per article, but for a batch content pipeline running overnight, that was acceptable.

</details>

<details>
<summary><strong>The "Systemische Schreibhaltung" anti-AI-detection framework</strong></summary>
<br/>

AI-generated German content has recognizable patterns: bullet-point lists with bold headers, formulaic transitions, "Key Takeaways" sections. Wikipedia and other sources flag these as primary AI signals. I built a writing framework based on German systems theory (Luhmann, Watzlawick) that explicitly bans these patterns. The prompts enforce organic paragraph flow, narrative synthesis instead of bullet points, circular causality instead of linear "problem to solution" structures, and acknowledgment of uncertainty. Every agent prompt includes a forbidden patterns list and a quality checklist. The result reads more like a consultant's perspective piece than a typical AI blog post.

</details>

<details>
<summary><strong>Word budget calculator for predictable article length</strong></summary>
<br/>

Without strict constraints, LLM-generated articles vary wildly in length. I built a word budget system that takes a target reading time (at 225 words per minute), distributes it across sections (62% main body, 16% synthesis, 11% intro, 11% conclusion), and enforces a plus or minus 10% tolerance. Each writing agent uses a word counter tool during generation and adjusts density in real time. This made output length predictable enough that the client could plan their editorial calendar around consistent article sizes.

</details>

<details>
<summary><strong>36-combination visual generation matrix</strong></summary>
<br/>

Carousel slides needed visual variety across articles without manual design work. I defined 6 color palettes (trust, energy, innovation, nature, bold, minimal) and 6 layout styles (classic, bold-hero, editorial, data-card, minimal-zen, dynamic-angle), giving 36 possible combinations. A visual prompt agent selects the palette and layout based on article content, then a combiner script assembles structured JSON prompts for Gemini. Every slide in a carousel uses the same palette and layout for consistency, but different articles get different visual identities.

</details>

<details>
<summary><strong>Centralized LLM output parsing with error recovery</strong></summary>
<br/>

Every Claude response passes through a centralized parser that strips markdown code fences, normalizes German quotation marks to ASCII, handles nested JSON strings, and provides error context when parsing fails. Rather than crashing the pipeline on a malformed response, the parser flags failures with contextual metadata so downstream nodes can decide whether to retry or skip. This made the system resilient enough to run unattended.

</details>

## My Role

Solo project, October to November 2025. I designed the full system architecture, built all five n8n workflows, wrote 48 JavaScript code nodes for data transformation and API integration, engineered the prompts for all AI agents (including the Systemische Schreibhaltung framework), integrated 11 external APIs, and delivered the production system to the client. Edulitix provided their brand guidelines and validated content quality.
