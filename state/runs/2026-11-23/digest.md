# AI digest — 2026-11-23

## TL;DR

- DeepMind's AlphaProof Code Formally Verifies Signal Protocol Security
- Anthropic Completes World's Largest IPO at $81.3B, Then Faces Nasdaq Rout
- Google DeepMind Ships Three Gemini 4 Variants in Two Weeks

## Trending


## DeepMind's AlphaProof Code Formally Verifies Signal Protocol Security

Google DeepMind introduced AlphaProof Code, an agentic framework that achieved formal verification of key security properties in the actual Signal protocol codebase — the cryptographic technology protecting billions of private conversations in Signal and Google Messages. Formal verification is the highest standard of software correctness, mathematically proving that code runs without flaws rather than testing for known bugs. The team reports that verifying Signal's protocol had long been considered a grand challenge in software security. The framework combines human expertise with AI agents to generate and check machine-checkable proofs at unprecedented depth. Two Minute Papers covered this in two separate videos calling it "The Best Thing AI Ever Did" and "The Impossible."

**Why it matters:** Moving formal verification from toy programs to production cryptographic protocols used by billions means AI can now meaningfully raise the security floor of real-world infrastructure — not just find bugs, but prove absence of entire classes of them.

Sources:
- [Google DeepMind](https://deepmind.google/blog/introducing-alphaproof-code/) — Introducing AlphaProof Code: a breakthrough in verifying complex software at depth
- [Two Minute Papers](https://www.youtube.com/watch?v=Cy7Wz6Z4TWU) — DeepMind Just Released The Best Thing AI Ever Did
- [Two Minute Papers](https://www.youtube.com/watch?v=gPNiuyYirfw) — DeepMind's AI Just Did The Impossible

---

## Anthropic Completes World's Largest IPO at $81.3B, Then Faces Nasdaq Rout

Anthropic sold $81.3 billion worth of shares in what the New York Times called the world's largest IPO, pricing at the top of its range or above per Bloomberg. Shares gained 17% on the first day of trading (CBS News), lifted by strong fundamentals: Claude traffic surged 24% in October, beating AI rivals (Forbes). The euphoria was short-lived — on day two, the Nasdaq erased all 2026 gains in a broad AI-sector sell-off, dragging Anthropic stock down with the market (Guardian, via HN). AI Explained noted the IPO came "after [Anthropic] promising imminent RSI [recursive self-improvement]," adding that the larger backdrop of model improvement trajectory and AI automation of AI research was the real story behind the headline numbers.

**Why it matters:** Anthropic's successful IPO validates the bet that safety-focused AI labs can command top-tier public market valuations — but the same-week sell-off illustrates how exposed the entire AI sector is to macro sentiment shifts.

Sources:
- [The New York Times](https://news.google.com/rss/articles/CBMifEFVX3lxTE1nQ3JieUUxQkdyelMxelhaUUdmaTFlSTFva2pnR2FHY08wbXdmT01JVk56aUVHRGtQRUFhc1J2SFR0cEp4THBGc3M3aGhlalE3MUlEb3dQbElfREZhYlVjemROWDRVRm51QXVIakZKM2pmZi03by1hUi1FN04?oc=5) — Anthropic Sells $81.3 Billion Worth of Shares in World's Largest I.P.O.
- [CBS News](https://news.google.com/rss/articles/CBMidEFVX3lxTE5zaXRWT25VRVcyM1NtbmRta1dHZWJZcHlKS1NPWUNmemJLZGxPd3lPRVlxc1ZfY0VuZXNuRm14Y015Vl9IMWNfc2Nsb0gxckNXR2UwcGRPN1RtTXZYWklKeWNIWEhtbUV5SUxpelJFYzc0eWZh?oc=5) — Anthropic shares gain 17% on first day of trading after record IPO
- [Forbes](https://news.google.com/rss/articles/CBMixgFBVV95cUxQcnY3SEdBcnM4NEVjV1hISVF0SUxqSjh4MWtkdkI4b1BGS0U0Vi0xV3lUbUVhR0dvalBHOElHX1NtVWJwNzlkb1N3WjBrbjdpZkkwQjZzVEJPVHlyOEphNG1rSUVMYWVYRFhreVhBeEFScFRBYXhmUmV1VGMyN2FWRFJJaFMwNl9PQ1owaTFXc0F5a1lOYXFBX2lnYWRvZndpYXJEazZDU1Ywai10eDd2aDFENWp5U1FMYjl0OS1ZdDJyOUZNMEE?oc=5) — Claude Traffic Surges 24% In October As Anthropic IPO Looms—Beating AI Rivals
- [Guardian / HN](https://www.theguardian.com/business/2026/nov/20/global-stock-markets-slump-anthropic-ipo-ai-sell-off) — Nasdaq erases all 2026 gains as AI sell-off dampens Anthropic's second day
- [AI Explained](https://www.youtube.com/watch?v=KGA7B_c_S4s) — Anthropic IPOs, GPT 6.2 Astra Arrives, But There's a Bigger Story
- [CNBC](https://news.google.com/rss/articles/CBMicEFVX3lxTFBuZ3QwZ1Qzd0FwWVhzOWhhbWZ5YWEzNTI0anpyemhZQXF6LVM1d202X3VSVGthTFNUaE13UlNfWUx5VkNhTEduOHctbWZtVlloME45dGFBMDA3OGpWdDhXdTUxNFVhSFpya21aMnpGVHHSAXZBVV95cUxORlNoeVVtbW1fLU1EY01EellhNHg0VldaY0Y5R3Y5enVEaTdZZTZENDJMWFNrblBqTEtORGZFRlZacjBwOWQ2ZXNjSF9KZFNsNkQ4WEtTallYdnVHMm5JRVBMYWl5bHhlb19QUzlIcUZOTXh2U1hB?oc=5) — Anthropic's record IPO collides with tech's worst week on Wall Street since 2020

---

## Google DeepMind Ships Three Gemini 4 Variants in Two Weeks

DeepMind released three distinct Gemini 4 models in rapid succession: Gemini 4 Carbon (November 10), Gemini 4 Hydrogen (November 12), and Gemini 4 Neon (November 18), each targeting different use cases across the capability-cost spectrum. Alongside the model releases, Google also launched the Gemini Decisions API — a decision model (yes/no, choice, rubric-scoring) priced at 10 cents per million input tokens, putting it in direct competition with OpenAI's GPT-6 Luna decision model at the same price and Jev at a cheaper 4.2 cents. Simon Willison updated his `llm-gemini` plugin (versions 0.37–0.38.1) to support each release in turn. AI Explained observed that "Gemini is catching up fast" in the multi-way frontier race.

**Why it matters:** Three models in two weeks signals Google is now operating a continuous-release cadence rather than big-bang launches, keeping API developers in a near-permanent state of integration work and preventing any competitor from holding a capability lead for long.

Sources:
- [Google DeepMind](https://deepmind.google/blog/introducing-gemini-4-neon/) — Introducing Gemini 4 Neon
- [Google DeepMind](https://deepmind.google/blog/introducing-gemini-4-hydrogen/) — Introducing Gemini 4 Hydrogen
- [Google DeepMind](https://deepmind.google/blog/gemini-4-carbon-is-now-available/) — Gemini 4 Carbon is now available
- [Simon Willison](https://simonwillison.net/2026/Nov/11/gemini-decisions-api/) — Gemini Decisions API
- [AI Explained](https://www.youtube.com/watch?v=583ThJIqQ7k) — Fable 5.2: The Self-Improvement Loop Keeps Loopin' (plus Gemini Carbon)

---

## OpenAI Launches GPT-6.2 Astra and Sol at 20% Lower Prices Than GPT-6

OpenAI released GPT-6.2 Astra (frontier) and GPT-6.2 Sol (versatile/everyday) on November 17. Astra sets a new quality bar for complex professional work: documents and slides more closely follow user templates, code is cleaner, and 3D/frontend output improves noticeably; it also scores higher than its predecessor on Agents' Last Exam (multistep professional tasks). Both models deliver more results per output token than GPT-6. Pricing dropped to $8/MTok input and $40/MTok output for Astra — 80% of the GPT-6 Astra price and now equal to Claude Fable 5.2 on the input/output cost ladder, per Simon Willison's analysis. Available as `gpt-6.2-astra` and `gpt-6.2-sol` in the API.

**Why it matters:** Simultaneous price cuts and capability improvements compress the frontier — GPT-6.2 Astra is now equally priced to Anthropic's best model while claiming quality gains, forcing the competitive pressure across the whole tier.

Sources:
- [OpenAI](https://openai.com/index/introducing-gpt-6-2-astra-sol) — Introducing GPT-6.2 Astra and Sol
- [Simon Willison](https://simonwillison.net/2026/Nov/17/gpt62-astra-and-sol/) — GPT‑6.2 Astra and GPT‑6.2 Sol
- [Two Minute Papers](https://www.youtube.com/watch?v=gl2U4fGTr6g) — OpenAI's New Breakthrough Is... Utter Chaos
- [AI Explained](https://www.youtube.com/watch?v=583ThJIqQ7k) — Fable 5.2: The Self-Improvement Loop Keeps Loopin' (plus Gemini Carbon)

---

## Local AI Ecosystem Matures: Inkling 2 Mini, llama.cpp v1.0, and Growing Adoption

Thinking Machines Lab released Inkling 2 Mini, a multimodal Mixture-of-Experts model designed specifically for consumer hardware: ~26B physical parameters but only 3B active per token, using a looped-transformer trick where certain layers repeat three times to pack more capacity into the active-parameter budget. It supports a 1M-token context and accepts both images and text; in Hugging Face's tests it benchmarks comparably to Qwen 3.8 27B. Separately, llama.cpp hit version 1.0.0, a symbolic milestone the Hugging Face blog called "a stronger foundation for the local AI ecosystem." A beginner's guide to local AI featuring Inkling, Qwen, and Unsloth drew 483 upvotes and 201 comments on Hacker News, while Pete Warden's interview on voice interfaces and local AI hardware generated significant discussion (273 pts).

**Why it matters:** The convergence of capable small models, mature inference runtimes (llama.cpp v1.0), and rising community interest signals that local AI is shifting from hobbyist niche to practical default for privacy-sensitive and latency-critical use cases.

Sources:
- [Hugging Face Blog](https://huggingface.co/blog/inkling2mini) — Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup
- [Hugging Face Blog](https://huggingface.co/blog/ggml-org/llama-cpp-v1) — llama.cpp v1.0.0: A stronger foundation for the local AI ecosystem
- [Hacker News](https://www.gpupartner.com/blog/beginners-guide-local-ai-inkling-qwen-unsloth) — A Beginner's Guide to Local AI with Inkling, Qwen, and Unsloth
- [Hacker News](https://thedataexchange.media/pete-warden-moonshine/) — Pete Warden on local AI, open models, voice interfaces, the future of hardware

---

## Claude Fable 5.2 Solves Black-Hole Physics and Claims Riemann Hypothesis Proof

Anthropic's Claude Fable 5.2 has solved two long-standing open problems in black-hole physics, with an official Anthropic research post confirming the results. Separately — and far more controversially — an Anthropic mathematician announced that he and Claude together proved the Riemann hypothesis, the most famous unsolved problem in mathematics and one of the Clay Millennium Prize Problems ($1 million prize). The Riemann claim, described in a preprint on hexagonmath.org, was covered by The New York Times, The Verge, Scientific American, the Wall Street Journal, and Business Insider, though peer review has not yet completed and mathematical community scrutiny remains intense.

**Why it matters:** If the Riemann proof holds up to peer review, it would be the most significant mathematical result in decades and the clearest demonstration yet that AI can operate as an independent contributor at the frontier of pure mathematics — not merely a tool, but a co-author.

Sources:
- [Anthropic](https://news.google.com/rss/articles/CBMibEFVX3lxTFBZUGhIZlEzczZ3OTFxcjBiRFJLUDhrZjhGM1hKRHdQWnYzV05NQUh0Y19Nb2d6WHlQNWR6UkZmWEp0YlE4endwZXJTdVNwUmN3LXQxUU5MaTFaQldqZkZNZjFHZWNiZFN6LV9UdQ?oc=5) — Claude Fable 5.2 solves two open problems in the physics of black holes
- [The Verge](https://news.google.com/rss/articles/CBMiswFBVV95cUxQaEZDbk4zRlNqQlluWm15Rk5CUTh6S2JuUHphM1N3MVBpRmJxTndYYm1tcElvaUxmZWxfVmhTY3M5RWVISzVxcllJUVZCZWtXeUV0Ui1pRTladU5ocGE3ZHlmXzgtN1lLZjZ3UUVWTndJRHJaODdxM1pnd0d2eG1zREFFVkpvWVBBOW0yaGlVc1dzeDZWalQtMVBlYVI4THN3dHQxYWRMVW5QTnNnSkd6RllzZw?oc=5) — Anthropic mathematician claims to have solved prestigious Millennium Prize problem with Claude
- [Scientific American](https://news.google.com/rss/articles/CBMi0wFBVV95cUxNcl9DRERIZlViX1BNaFBRYU1WbjI4ejNhb2x6b2d1aXJRenVWQ3NtUUttb1VvTnRYUWNvUE5pQy1vbkpvcEpXeHU0bldwVXpfM3pwdzVtMjJyT3BvcTdyU0lZQUdtdzJEN2xoa1AtR1prQkd3Q1FDakxiZi1XRWVnSmt5aHNYTzlvRDhWcXl3emNNd2NNTTNESWF5bnFiWk5kYWZVQkdiSHFtX2RVYjlrNElMOV9lQ1c1R0dLQnN5RlRqemlIR0huTGhzMjZMb1ZRNU5r?oc=5) — Anthropic mathematician proves Riemann hypothesis, most famous problem in all of math
- [The New York Times](https://news.google.com/rss/articles/CBMijAFBVV95cUxQMU96R3pxbVo0NDIzSUl5Szd6T0VkZzRUY1F3RE9NUnRPWU1tbnBRZkVPOWNDclpHX3hUTXo1QndXdENHb2Q1cFU2WnVwLWp0eG00dDFWcTBNR042Y3NFdUdtZGY4ODZUSnRTMFZGUnNFNFYyRGdvaHJCdVNra2k0T2NTeDZnbTdHcE83WQ?oc=5) — Anthropic Mathematician Claims to Have Solved Math's Most Famous Problem
- [Two Minute Papers](https://www.youtube.com/watch?v=1jPdehG3Hms) — Claude AI Solved The Secret Of Black Holes

---

## Also noted

- [Anthropic brings Claude to Google Meet to tackle tasks live - Reuters](https://news.google.com/rss/articles/CBMiogFBVV95cUxPa1lkekszdzZzWXNDOXRjbGg1SWhiaFR5NXZrWVNuSjluX0xOX1BQcm9YZDlneHJJU3dEOXA4Z0pvY09pbXhua1pGWlJKWU51OVNmVFdTNzY1QWN2cjl0b0ttTHR1b0cyQW9RX0habzJ3MVp1dHc2YXh6RGZLNHJGY3hCMlhsakFsOEUtSWJXUWVpb3I5eHpmcGNhVm5JTlo2VVE?oc=5) — *Google News — Anthropic*
- [Anthropic wants Claude to join your meetings - Axios](https://news.google.com/rss/articles/CBMifkFVX3lxTE43RzRod0FibUhPX1ZYX09KMHdodFZMQWNOcFR1dGh5Q2dsaDJ1QjhjWjIzbWhJamI4SGtJUHQ1S3V0YUZWYnp3bWowbXhUMWhpMUxObFNpakVHNm9yZ1VKbzJqTUNwekNUNG15ZGhTdkxJVWdicktQOFNMVHJFZw?oc=5) — *Google News — Anthropic*
- [Anthropic launches Claude Meetings to turn workplace discussions into plans and tasks - TechCrunch](https://news.google.com/rss/articles/CBMivAFBVV95cUxQdkN0VWFWT3BuM1RBTG1ZWVp6TWs3RVpNZ2JHSGp2Q0NmcEh6Z3p6anZYY1FYYXpSTXRYZ2hoX2dXY2MyaXdGSXptUFlxWXhMRmVyLVgwbEw0N05PTWJmMmF5bE9uYzF5RkhGOHpueGpuUzA3UE5mekh1UE1oWmp1dWhvWTVEaHhacXJkb0poVklsRWd1V2xWVkpuWlZBbDQ3X3RHajUzWmlabGM5Wml4Ni1KWDZLOV9PYlhPag?oc=5) — *Google News — Anthropic*
- [Deploying Daybreak Red](https://openai.com/business/learn/deploying-daybreak-red) — *OpenAI News*
- [Get started with Daybreak Blue](https://openai.com/business/learn/daybreak-blue-onboarding-demo) — *OpenAI News*
- [Explore the Codex Security Plugin](https://openai.com/business/learn/codex-security-plugin-demo) — *OpenAI News*
- [See PR scans in action](https://openai.com/business/learn/pr-scans-demo) — *OpenAI News*
- [Combatting adversarial distillation](https://openai.com/index/combatting-adversarial-distillation) — *OpenAI News*
- [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox) — *OpenAI News*
- [AI Supply Chain Security: What Canary Tokens Found](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens) — *Hacker News (AI, 100+ pts)*
- [Token fraud is here and it’s BAD (YouTube)](https://simonwillison.net/2026/Nov/20/token-fraud-is-here-and-its-bad/) — *Simon Willison*
- [AlphaGenome 2: Deciphering how cells read DNA to better understand disease](https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/) — *Google DeepMind*
- [Gemini Robotics 2.5 accelerates real-world general dexterity](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/) — *Google DeepMind*
- [AI is becoming a disaster for the climate](https://www.bloodinthemachine.com/p/ai-is-becoming-a-disaster-for-the) — *Hacker News (AI, 100+ pts)*
- [AI is giving everyone the same advice](https://a90.com/experiments/same-advice/) — *Hacker News (AI, 100+ pts)*
- [AI isn't replacing your job. It's turning it into low-paid gig work](https://restofworld.org/2026/ai-jobs-skills-gig-work/) — *Hacker News (AI, 100+ pts)*
- [The AI Hype Index: AI is everywhere](https://www.technologyreview.com/2026/11/18/1148650/ai-hype-index-ai-is-everywhere/) — *MIT Technology Review AI*
- [Frostbite: A new CPU architecture discovered, designed and verified by AI](https://architectlabs.com/blog/frostbite) — *Hacker News (AI, 100+ pts)*
- [Select Styling Specimens](https://simonwillison.net/2026/Nov/22/select-styling/) — *Simon Willison*
- [Muru](https://simonwillison.net/2026/Nov/21/muru/) — *Simon Willison*
- [Quoting Ravi Vakil](https://simonwillison.net/2026/Nov/20/ravi-vakil/) — *Simon Willison*
- [Quoting Levent Alpöge](https://simonwillison.net/2026/Nov/20/levent-alpoge/) — *Simon Willison*
- [PostgreSQL 19 Released](https://simonwillison.net/2026/Nov/19/postgresql-19/) — *Simon Willison*
- [datasette-arrows 0.1a0](https://simonwillison.net/2026/Nov/18/datasette-arrows/) — *Simon Willison*
- [Quoting Daniel Stenberg](https://simonwillison.net/2026/Nov/18/daniel-stenberg/) — *Simon Willison*
- [The PSF end-of-year fundraiser](https://simonwillison.net/2026/Nov/18/psf-end-of-year-fundraiser/) — *Simon Willison*
- [External sandboxes for coding agents](https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents/) — *Simon Willison*
- [Running the full server-side Datasette Python app in the browser with service workers and Pyodide](https://simonwillison.net/2026/Nov/17/datasette-lite/) — *Simon Willison*
- [Quoting Go Proverbs](https://simonwillison.net/2026/Nov/17/go-proverbs/) — *Simon Willison*
- [llm 0.37.3](https://simonwillison.net/2026/Nov/16/llm/) — *Simon Willison*
- [datasette-maplibre 0.1a0](https://simonwillison.net/2026/Nov/15/datasette-maplibre/) — *Simon Willison*
- [datasette 1.0a43](https://simonwillison.net/2026/Nov/15/datasette/) — *Simon Willison*
- [datasette 0.65.6](https://simonwillison.net/2026/Nov/15/datasette-2/) — *Simon Willison*
- [datasette-apps 0.4a0](https://simonwillison.net/2026/Nov/15/datasette-apps/) — *Simon Willison*
- [datasette-agent 0.6a0](https://simonwillison.net/2026/Nov/15/datasette-agent/) — *Simon Willison*
- [datasette-llm 0.1a11](https://simonwillison.net/2026/Nov/14/datasette-llm/) — *Simon Willison*
- [datasette-vega 0.7](https://simonwillison.net/2026/Nov/14/datasette-vega/) — *Simon Willison*
- [datasette-cluster-map 0.19](https://simonwillison.net/2026/Nov/13/datasette-cluster-map/) — *Simon Willison*
- [datasette-leaflet 0.3](https://simonwillison.net/2026/Nov/13/datasette-leaflet/) — *Simon Willison*
- [llm 0.37.2](https://simonwillison.net/2026/Nov/11/llm/) — *Simon Willison*
- [aws-emulator](https://simonwillison.net/2026/Nov/11/aws-emulator/) — *Simon Willison*
- [Browse tools.simonwillison.net by tag](https://simonwillison.net/2026/Nov/11/tools-tags/) — *Simon Willison*
- [Perplexity and Intelligence](https://openai.com/index/perplexity-and-intelligence) — *OpenAI News*
- [Can AI help scientists identify promising drug candidates?](https://openai.com/index/introducing-medchembench) — *OpenAI News*
- [How OpenAI’s Performance Factory keeps ChatGPT fast](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast) — *OpenAI News*
- [The Silent Consensus](https://openai.com/index/the-silent-consensus) — *OpenAI News*
- [Research acceleration: The jagged frontier](https://openai.com/index/research-acceleration-jagged-frontier) — *OpenAI News*
- [How Sumitomo Life’s leaders helped teams adopt ChatGPT Enterprise](https://openai.com/business/customer-stories/sumitomo-life) — *OpenAI News*
- [Managing frontier AI risk: From training to deployment](https://openai.com/index/managing-frontier-ai-risk) — *OpenAI News*
- [Advancing chip design with OpenAI models](https://openai.com/index/advancing-chip-design-with-our-models) — *OpenAI News*
- [Le Groupe Figaro and OpenAI partner to bring Le Figaro journalism to ChatGPT](https://openai.com/index/le-groupe-figaro-and-openai-announce-partnership) — *OpenAI News*
- [Strengthening NATO and allied cyber defenses with AI](https://openai.com/index/strengthening-nato-allied-cyber-defences-ai) — *OpenAI News*
- [Introducing ChatGPT for Sales](https://openai.com/index/introducing-chatgpt-for-sales) — *OpenAI News*
- [Introducing OpenAI for Chile](https://openai.com/index/introducing-openai-for-chile) — *OpenAI News*
- [Broadening access to AI for scientists](https://openai.com/index/expanding-chatgpt-for-academic-researchers) — *OpenAI News*
- [Strengthening the fight against online child sexual abuse with new tools and support](https://openai.com/index/strengthening-online-child-safety) — *OpenAI News*
- [Science at the Frontier: How scientists use ChatGPT](https://openai.com/index/science-at-the-frontier) — *OpenAI News*
- [How Revolut raises ambition without lowering the bar](https://openai.com/business/customer-stories/revolut) — *OpenAI News*
- [LVMH’s Media Division announces strategic partnership with OpenAI](https://openai.com/index/lvmh-media-division-partnership) — *OpenAI News*
- [Our first phase of embedded assessments](https://openai.com/index/our-first-phase-of-embedded-assessments) — *OpenAI News*
- [The King’s Trust and OpenAI launch £1m partnership](https://openai.com/index/the-kings-trust-and-openai) — *OpenAI News*
- [Introducing harness adapters: adapt your favorite model to your harness to improve performance and cost](https://huggingface.co/blog/harness-adapters-at-scale) — *Hugging Face Blog*
- [DaisyRose-27B: Pushing the Frontier of Post-Training Efficiency](https://huggingface.co/blog/RadixArk/daisyrose-27b-pushing-the-frontier-of-post-trainin) — *Hugging Face Blog*
- [Why your fine-tuning job takes longer than the FLOPs say](https://huggingface.co/blog/Dharma-AI/predicting-fine-tuning-time) — *Hugging Face Blog*
- [Time-Series Models in the Streamhouse: A New Frontier and Use Cases](https://huggingface.co/blog/ibm-research/time-series-powered-streamhouse) — *Hugging Face Blog*
- [180B Parameters, 32GB of RAM: Pushing MoE Inference to the Limit with Transformers](https://huggingface.co/blog/moe-expert-streaming) — *Hugging Face Blog*
- [LLMON: An LLM-Native Markup Language, now in Granite 4.1 3B and 8B](https://huggingface.co/blog/ibm-granite/llmon-an-llm-native-markup-language-now-in-granite) — *Hugging Face Blog*
- [The Definitive Fine-Tuning Guide for 3D Generation Models](https://huggingface.co/blog/3d-lora-finetuning) — *Hugging Face Blog*
- [Token Pooling-Aware Training for Multi-Vector Embedding Models](https://huggingface.co/blog/token-pooling) — *Hugging Face Blog*
- [Pay for Hugging Face Hub with your Google Cloud Account](https://huggingface.co/blog/hub-gcp-marketplace) — *Hugging Face Blog*
- [Decision Models in Hugging Face](https://huggingface.co/blog/decision) — *Hugging Face Blog*
- [Your Experts Have Partners. There's HOPE for Keeping Them Together](https://huggingface.co/blog/amazon/higher-order-pruning-experts) — *Hugging Face Blog*
- [Hugging Face and OpenRouter join forces to make open-weight models easy to run](https://huggingface.co/blog/openrouter) — *Hugging Face Blog*
- [Build a Robot Pick-and-Place Simulation with SimReady Assets](https://huggingface.co/blog/nvidia/simready-assets-robot-pick-and-place) — *Hugging Face Blog*
- [XYBench: Helping with the problem behind the question](https://huggingface.co/blog/allenai/xybench) — *Hugging Face Blog*
- [Import AI 481: AI sub-contractors; a wet lab for AI; and subterfuge during development](https://jack-clark.net/2026/11/16/import-ai-481-ai-sub-contractors-a-wet-lab-for-ai-and-subterfuge-during-development/) — *Import AI (Jack Clark)*
- [Import AI 480: Self-sustaining space economies; AI for science progress, and Meta builds perfect hands for a superintelligence](https://jack-clark.net/2026/11/09/import-ai-480-self-sustaining-space-economies-ai-for-science-progress-and-meta-builds-perfect-hands-for-a-superintelligence/) — *Import AI (Jack Clark)*
- [GTA 6, Crime, Heists, Mafia, Gangs, Prison, Corrupt Cops, Miami & Money | Lex Fridman Podcast #505](https://www.youtube.com/watch?v=v1X9Fqs5a14) — *Lex Fridman*
- [Russia-Ukraine War: Putin, Zelenskyy, Drones and the Future of Warfare | Lex Fridman Podcast #504](https://www.youtube.com/watch?v=2hJkprFnzhY) — *Lex Fridman*
- [AI Can Do Everything…Except This](https://www.youtube.com/watch?v=x7iwI6WfWS0) — *Two Minute Papers*
- [Is Software Over?](https://www.youtube.com/watch?v=vug73goPJaM) — *Two Minute Papers*
- [Show HN: I built a game where you are an LLM's subagent](https://github.com/gulivan/worker755) — *Hacker News (AI, 100+ pts)*
- [The Mythology of Conscious AI](https://www.noemamag.com/the-mythology-of-conscious-ai/) — *Hacker News (AI, 100+ pts)*
- [Pandex – Official European Law for AI Agents, over MCP](https://www.pandex.io) — *Hacker News (AI, 100+ pts)*
- [ClawDOS – An AI coding agent for DOS](http://ricapar.net/ClawDOS/) — *Hacker News (AI, 100+ pts)*
- [Google workers tell their employer not to punish schools that don't want AI](https://www.motherjones.com/politics/2026/11/google-alphabet-union-school-ai-protest-gemini-workers-petition/) — *Hacker News (AI, 100+ pts)*
- [Restricting AI agents in mobile operating systems platforms from capturing data](https://signal.org/blog/protecting-your-privacy/) — *Hacker News (AI, 100+ pts)*
- [Should governments slow frontier AI? Jacob Coxon and Robin Hanson debate [video]](https://www.youtube.com/watch?v=lwfewYL7X0o) — *Hacker News (AI, 100+ pts)*
- [Chrome AI features wasting much bandwidth](https://perishablepress.com/chrome-ai-wasting-much-bandwidth/) — *Hacker News (AI, 100+ pts)*
- [Fuck Your AI Safeguards](https://ounapuu.ee/posts/2026/11/19/unsafeguards/) — *Hacker News (AI, 100+ pts)*
- [The AI Superintelligence Debate Has Serious Flaws](https://spectrum.ieee.org/ai-superintelligence-debate) — *Hacker News (AI, 100+ pts)*
- [AI will not make you rich (2025)](https://colossus.com/article/ai-will-not-make-you-rich/) — *Hacker News (AI, 100+ pts)*
- [Perplexity and Intelligence](https://openai.com/index/perplexity-and-intelligence/) — *Hacker News (AI, 100+ pts)*
- [Anthropic says Claude writes and reviews 90% of its team's code. The catch is how it checks the work. - The New Stack](https://news.google.com/rss/articles/CBMiakFVX3lxTFBubFFkd0ZmODhXb3FwN2tYNTRHT2hLbTdDZ0taWDJncU1OdTBqTmJ0eDQ0UGlfSUtTb0FLdXNtcUdncnZiMW1hc1N4ejVPWVk2SkRGajRndFRkTjExMXZwU1dZQXhEaGQteUE?oc=5) — *Google News — Anthropic*
- [Anthropic | History, Controversies, & Claude AI - Britannica](https://news.google.com/rss/articles/CBMiWkFVX3lxTE41Q1h2QkF0SGRpMFZSMVN5al9RNkhQLTR4MDc0cHJNbndmdndTbHE5cGswRFk4SS1JbVhmXzdWNm5KRDlJa3FiUkt6T01MZUNiTjhON2R6cFJtQQ?oc=5) — *Google News — Anthropic*
- [Anthropic says outdated prompting habits are slowing down Claude Opus 5.5 - The Decoder](https://news.google.com/rss/articles/CBMinwFBVV95cUxQTFM5cnNsaGNIMzZfVDNWZ19qWUg3c0UtNVZLdUdMbzc4ZS1uTGJ0VnN2dFItbVV5Q0VCMno4RGxNV05nQWd3ZDhlaVFIT3JZS0JMVFpMaUR0VlR5TGFROXpZMGwxUXBYdE9YUmtpZlZ5RVVSX0VYN1EzR2RTWW1UX0FGWHFxZVB0OUNvcEpPdDdvRUJMazNjdVRkM1RIdzA?oc=5) — *Google News — Anthropic*
- [What Is Anthropic? - Built In](https://news.google.com/rss/articles/CBMiT0FVX3lxTFBHOWtkbkhKSl9zSll1T3Nwd2tyV1RxUWM2czhkWmQzQW51eDVnSHN2eFVZUmpPZ0E3RFVsOHJad1RzTVN5QXdZalotWU96aFk?oc=5) — *Google News — Anthropic*
- [Anthropic is betting AI can help conquer disease and generate big bucks in the bargain - CBS News](https://news.google.com/rss/articles/CBMifkFVX3lxTE81UkNkV1FqUGFLWWU4NEp1R000MjhvVkppcTQ3UXRKMFh3d2hXbmpaUVoyT2t4SkFqNEMyNFRBcXRhLVYyX0o5eHRFQ180NUFrWnZkRzJKckVCRVFyYzA1MTFjX2RxdDNnY3VJQ3Rwdmp0VW5QVnRxVWNacHVMdw?oc=5) — *Google News — Anthropic*
- [Anthropic's Claude Fable 5.2 Beats GPT-6 Cyber in Multi-Stage Cyberattack Benchmark - The Hacker News](https://news.google.com/rss/articles/CBMigwFBVV95cUxOaXJOZE13aW5YNlFwQkNJUXA1dEZlUzd3c1l5c2t2MFh2V0RWVWV5ZXVpM004cmhReWs4MndrUVVFWEpENWM1NHpOaTFVQUhlNTB2ZThVVWQ2ZFl2U0tIbXYxaXpvZmNoLXNxSDl5QTB6dWFvalVjRWY0OXVFLUNxQnhhTQ?oc=5) — *Google News — Anthropic*
- [Anthropic Takes On Google And Microsoft With Claude Sheets - Engadget](https://news.google.com/rss/articles/CBMilwFBVV95cUxPZXRWOExBd2xhc1VhNmZQY1lLQ2R6b3VhZ2kzVm1nMUJfb1RLbnNiaW5LcW1UVUdiQXRqRGlXZHFwODZMSHhsZC1JdXViZTNtUFh3a2JJWWNzdHFCYXlQMWFXeGNIbDVHOFJ3Ni1pRVRwZ0N4Njc0M2ZrVUxBR2FCaHFSMWZ1UFNPMzdKbnEzcUZwaE5BMXU0?oc=5) — *Google News — Anthropic*
- [Anthropic says Claude Mythos Preview cut AMD MI355X onboarding from up to 12 months to around three days - Tom's Hardware](https://news.google.com/rss/articles/CBMi-gJBVV95cUxPOU9Ya2ZrUXUyZExIcjU2VnhsYXBZY0cxWEplUlNTY29BTVp5ZjRtaDlzZWNHLWNUTnhRMFdJaHpsMGlUV1k0dUhDOFc5OE95MWZBYjB4eHBNa0RVaWktY3FUNFpYMm9ibGRfQW1PdE5oa1RXSm4yNTkwM0dka3dRUUlicEllMlF2Q21vcWxRRGtCNGRZRExnUUVLaXFjLWJ1M2w4NFF0X1NwMmtVUHp0ZUM3TmptcjBEZDFUOXplOXJHcTJFUXExOFpickhnNXJ0QnBNbllJajQ5cERWRjA1VzJoU2xpeHItMHZHX2VjQmp1WmR1UVBBSVlkMmFzbVc4Y2d4X0U1djF6QlBZUUhSYmRJdzZLeEVqcHhNT3d1d2ZmN3Y2dHM3dU80XzZhMVpzeEkyTlZlMWpSUERkLU80WjZuenZvMGlNbXdienBrRFRJZkFuNldZVzJid1F6NEZMVDhJTUpHZmhJaEpzSEdZblFYcEJtZzI5VFE?oc=5) — *Google News — Anthropic*
- [The Briefing: Work at the Frontier Livestream - Anthropic](https://news.google.com/rss/articles/CBMieEFVX3lxTE1fMGF2ME1UdVVESHBBdTVhMV94M204WXBRMjN1VHJXTVpwb0ozelMwRFJQdHR3eXpEdDBiLV9LSXl0NlRfOW1WZmVvWmpkanBJaEFHYjZVOHZaOE1IMzVkcUhaTTlsVTdJUF9wbTNPYVZ4R0RJMU0yUw?oc=5) — *Google News — Anthropic*
- [The most misunderstood graph in AI just got a major update](https://www.technologyreview.com/2026/11/20/1149399/the-most-misunderstood-graph-in-ai-just-got-a-major-update/) — *MIT Technology Review AI*
- [The Download: inside the quest to make our minds immortal](https://www.technologyreview.com/2026/11/20/1149371/the-download-quest-to-make-minds-immortal/) — *MIT Technology Review AI*
- [The Download: a living liver, a billion-dollar battery deal, and AI hype](https://www.technologyreview.com/2026/11/19/1148979/the-download-liver-kept-alive-sila-battery-deal-ai-hype/) — *MIT Technology Review AI*
- [A human liver has been kept alive outside the body for a record seven weeks](https://www.technologyreview.com/2026/11/19/1148934/a-human-liver-has-been-kept-alive-outside-the-body-for-seven-weeks-setting-a-record/) — *MIT Technology Review AI*
- [What a billion-dollar deal says about the US battery market](https://www.technologyreview.com/2026/11/19/1148922/sila-panasonic-battery-deal/) — *MIT Technology Review AI*
- [The Download: AI learns to smell and hydropower struggles](https://www.technologyreview.com/2026/11/18/1148845/the-download-ai-learns-to-smell-hydropower-struggles/) — *MIT Technology Review AI*
- [This smell startup says its AI nose is as good as a human’s](https://www.technologyreview.com/2026/11/18/1148816/smell-startup-osmo-ai-nose-good-as-humans/) — *MIT Technology Review AI*
- [Roundtables: Inside the Quest for Cognitive Immortality](https://www.technologyreview.com/2026/11/17/1148049/roundtables-inside-the-quest-for-cognitive-immortality/) — *MIT Technology Review AI*
- [Hydropower hit record lows in the US Southwest this summer](https://www.technologyreview.com/2026/11/17/1148742/hydropower-drought-colorado-river/) — *MIT Technology Review AI*
- [Advancing computer-use agents for healthcare teams](https://openai.com/index/advancing-computer-use-for-healthcare-teams) — *OpenAI News*
- [More ways to move care forward with ChatGPT for Healthcare](https://openai.com/index/more-ways-to-move-care-forward-with-chatgpt-for-healthcare) — *OpenAI News*

