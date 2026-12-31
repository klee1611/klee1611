# Kuo-Hsiu (Kourtney) Lee

**Senior Backend & Applied AI Engineer**

I design the system, then I build it.

I have spent 7+ years designing and building backend systems at HTC VIVERSE, HTC VIVE and Synology. At HTC VIVERSE, I redesigned the WebRTC core around multiple workers, raising capacity from 300 to 4,500+ concurrent streams per event. At HTC VIVE, I moved the backend from Flask to async FastAPI and cut API response time by 85%. The open-source template I wrote, [cookiecutter-fastapi-mongo](https://github.com/klee1611/cookiecutter-fastapi-mongo), became the backend standard there.

I build AI agents you can trust with real actions. The model suggests, the system checks, and a person approves anything that can't be undone.

## Patents

Sole inventor of one granted US patent and one pending US patent application, both assigned to HTC.

- [US12794845B2](https://patents.google.com/patent/US12794845B2/en) (granted November 2026): sends fewer position updates in shared virtual spaces based on the zones users are in.
  Internal experiments showed 85% fewer position messages.
- [US20250363378A1](https://patents.google.com/patent/US20250363378A1/en) (pending): uses reinforcement learning to manage position information based on what each user can see.

## Selected projects

### [Retcon](https://github.com/klee1611/retcon): a memory firewall and undo button for AI agents
Retcon checks every memory write, quarantines the ones that fail, and can roll memory back. Preliminary, not yet merged: In a preliminary phase 1 evaluation, successful memory-poisoning attacks fell from 24/24 to 6/24 with Retcon on. Retcon wrongly quarantined 8 of 12 normal memories, and both extraction attacks still succeeded (2/2). Built with LangGraph and MongoDB Atlas.

### [Peak Season](https://github.com/klee1611/peak-season): where autumn leaves and cherry blossoms are at their peak, for $0/month
An open model, Gemma, judges public nature photos on free GitHub Actions and shows which nearby places are at their seasonal peak.
It matched human labels 81% of the time on photos it had not seen.

### [Mumble](https://github.com/klee1611/mumble): voice memos that sort themselves overnight
Record voice memos during the day. Overnight, open models turn them into to-dos, calendar events and notes.
In a demo week, 9 memos became 16 to-dos, events and notes.

### [Unhaunt](https://github.com/klee1611/unhaunt): finds the online accounts you forgot, and asks before deleting anything
Unhaunt finds forgotten accounts from Gmail headers and sends a deletion request only after you sign in again to approve it.
It won Best Use of Ultramarine in the Hacktoberfest 2026 Open-Source AI Challenge.

## AI apps I built for developer challenges and hackathons

In 2026, I entered eight developer challenges and hackathons. Some of the AI apps I built for them:

- [PantryLens](https://github.com/klee1611/PantryLens), DEV Google Gemma 4 challenge: turns a photo of a fridge or pantry into a recipe. Gemma, an open AI model, identifies the ingredients.
- [AuroraPath](https://github.com/klee1611/AuroraPath), DEV Earth Day Weekend Challenge: an aurora dashboard that plans low-carbon routes to see the northern lights.
- [Maple Route](https://github.com/klee1611/maple-route), DEV Sanity Challenge: answers Canadian immigration questions from official pages and checks each claim against its source.
- [HackathonSniper](https://github.com/klee1611/HackathonSniper): an AI agent that finds and evaluates hackathons and developer events. I entered it in DEV's Notion MCP Challenge; MCP is a standard for connecting AI to tools.

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/kuo-hsiu-lee/) · [Portfolio](https://klee1611.github.io/) · [DEV](https://dev.to/kourtneylee1611) · [X](https://x.com/KourtneyLee1611)
