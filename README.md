# Kuo-Hsiu (Kourtney) Lee

**Senior Backend & Applied AI Engineer**

I design the system, then I build it, for production and hackathons.

## What I've built in production

I've spent 7+ years designing and building backend systems at HTC VIVERSE, HTC VIVE and Synology. At HTC VIVERSE, the WebRTC core, the real-time streaming layer behind its 3D virtual worlds, hit a single-core CPU limit. I redesigned it to run across multiple workers, taking a single event from 300 to 4,500+ concurrent streams. At HTC VIVE, I moved the backend from Flask to async FastAPI and cut API response time by 85%. The open-source template I wrote along the way, [cookiecutter-fastapi-mongo](https://github.com/klee1611/cookiecutter-fastapi-mongo), became HTC VIVE's backend standard. I'm also the sole inventor of one granted US patent, [US12794845B2](https://patents.google.com/patent/US12794845B2/en), and one pending US patent application, [US20250363378A1](https://patents.google.com/patent/US20250363378A1/en), both on position updates in shared virtual spaces and both assigned to HTC.

## AI projects I've built

Since late 2025, I've been building AI projects, most of them for hackathons and developer challenges.

[Unhaunt](https://github.com/klee1611/unhaunt) finds the online accounts you've forgotten by reading your Gmail headers. In my tests, the model sometimes wanted to delete accounts I still use. That's why my agents follow one rule: the model suggests, the system checks, and a person approves anything that can't be undone. In Unhaunt, no deletion request goes out until you sign in again to approve it. It won Best Use of Ultramarine in the Hacktoberfest 2026 Open-Source AI Challenge.

I also built projects around everyday questions. Where are autumn leaves or cherry blossoms at their peak near you? [Peak Season](https://github.com/klee1611/peak-season) answers that by having Gemma, an open AI model, judge public nature photos on free GitHub Actions. What can you cook with what's in the fridge? [PantryLens](https://github.com/klee1611/PantryLens) turns a photo into a recipe. I entered both in developer challenges.

## What I'm exploring now

I started [Retcon](https://github.com/klee1611/retcon) at MongoDB's Agents in Context hackathon, and I'm still building it. An AI agent with long-term memory remembers what it reads, so a product review can quietly change where your refunds go. Retcon checks every memory before it's saved and can roll memory back to any point. I'm running early evaluations; the work is preliminary. Next, I'm growing it into a fuller context layer for agents: removing duplicate memories, resolving stale and conflicting ones, fitting retrieval into a token budget, and compressing and retiring old context, with each step measured on the same evaluation before and after.

Agent memory is where I want to keep going: an agent you can trust with real actions also needs memory you can trust.

I'm always happy to talk about agent memory, backend systems, or whatever you're building. Find me on [LinkedIn](https://www.linkedin.com/in/kuo-hsiu-lee/) or [X](https://x.com/kourtneylee1611), or see more on [DEV](https://dev.to/kourtneylee1611) and my [portfolio](https://klee1611.github.io/).
