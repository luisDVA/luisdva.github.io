---
title: "Recognizing the people moving R+AI forward"
excerpt: "Ten humans deserving thanks for their early, visible, and meaningful contributions"
category: rstats
tags:
  - R
  - gander
  - LLMs
  - AI
  - blogging
header:
  overlay_image: /assets/images/featureCollage.png
  overlay_filter: "0.6"
---


While preparing a long overdue update to my [LLM tools for R](http://luisdva.github.io/llmsr-book){:target="_blank"} site I started thinking more about people rather than code or packages and how certain individuals have moved the particular field of R+AI forward.

In no particular order and without any specific criteria, I wanted to write this short post to recognize my personal 'influencers' in the topic. These are some people who I think were way ahead of the curve and/or generally made useful, visible, and meaningful contributions to bringing LLM tools and workflows to the R language. This also includes writing accessible examples and materials and generally teaching us how to interact with these novel developments. I've listed and linked some of the relevant materials that have influenced me in this topic.


<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/melissa-van-bussel.jpg" alt="Melissa van Bussel" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://www.melissavanbussel.com" target="_blank" rel="noopener noreferrer">Melissa van Bussel</a></h2>

This year's posit conference (posit::conf(2026)) was very heavy on AI, which is not really unexpected and reflects current trends. However, in 2024 posit conf focused more on multilingual work, the novelty of Positron as a Data Science IDE, and some new developments for Quarto. Back then Melissa gave the keynote "Practical Tips for Using Generative AI in Data Science Workflows" that included some of the earliest work I've seen in the topic. Keep in mind that the models back then weren't very good, and the web wasn't flooded with courses and tutorials, yet this keynote already mentioned many pieces of AI-assisted work we now take for granted and also many of the workflows mentioned in the talk are now commonplace. 
 
Watch the Keynote on YouTube: [Practical Tips for Using Generative AI in Data Science Workflows](https://www.youtube.com/watch?v=rPeOdc8jTSE){:target="_blank"}


<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/juan-cruz-rodriguez.jpg" alt="Juan Cruz Rodriguez" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://jcrodriguez.rbind.io/" target="_blank" rel="noopener noreferrer">Juan Cruz Rodriguez</a></h2>

As an example of Juan's vision, early commits for the [`chatgpt`](https://cran.r-project.org/package=chatgpt){:target="_blank"} R package date to January 2023. This is likely one of the first public examples of a coding assistant that used an API to generate code inside RStudio. Then in August of 2025 Juan released early versions of [MyOwnRobs](https://github.com/MyOwnRobs/myownrobs){:target="_blank"}, a complete coding agent with tool calling and chat that ran in the RStudio viewer pane. Most of this work predates similar efforts, and modern agent and harness tools reflect what Juan was thinking of early on. Even the [`rco`](https://jcrodriguez1989.github.io/rco/){:target="_blank"} package from 2019 for optimizing R code shows lots of initiative. I was fortunate enough to coauthor a software note and also teach an 'LLM in R' workshop with Juan online and learned a lot while we were preparing the materials.


<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/nic-crane.jpg" alt="Nic Crane" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://niccrane.com/" target="_blank" rel="noopener noreferrer">Nic Crane</a></h2>

Nic does some very cool work with the arrow ecosystem for R, but on top of that there is a long history of helpful contributions for working with LLMs in R. This includes courses, blog and social media posts, and conference talks. I had the chance to see Nic's forward-thinking outlook when we submitted a proposal for ISC funding last year and recently had the chance to hang out during LatinR, where Nic gave a great keynote on learning with AI. 

Relevant talks and posts:
- [Learning with AI](https://niccrane.com/posts/learning-with-ai-latinr/){:target="_blank"}
- [Hacking Productivity with LLMs](https://www.youtube.com/watch?v=_nhDYt0f5yc){:target="_blank"}
- [LLM-Assisted Issue Triage for Open Source Maintainers](https://niccrane.com/posts/llm-issue-triage/){:target="_blank"}
- [Experimenting with LLM Applications in R](https://www.youtube.com/watch?v=RQ_8tToedMk){:target="_blank"}


<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/javier-orraca-deatcu.jpg" alt="Javier Orraca-Deatcu" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://www.javierorracadeatcu.com/" target="_blank" rel="noopener noreferrer">Javier Orraca-Deatcu</a></h2>

Javier is very active on social media, always trying out cool new things that include R, Python, and databases, and it's always cutting-edge stuff. For example: this approach to [RAG for coding in R](https://www.javierorracadeatcu.com/posts/2025-03-07-vector-db-and-rags/){:target="_blank"} from 2025 that uses chromaDB and predates most 'mainstream' approaches to this same task. Javier also built a [tidymodels MCP server](https://www.javierorracadeatcu.com/posts/2026-10-17-archiving-tidymodels-mcp/){:target="_blank"} (now archived because of skills) in early 2025, always ahead of the curve. Be sure to follow Javier for cool content and suggestions on new tools to try out, just a few days ago I saw some work with DuckDB and deployed models and his recommendation of the [Pi coding agent](https://pi.dev/){:target="_blank"}, which looks quite cool.

<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/yanina-bellini-saibene.jpg" alt="Yanina Bellini Saibene" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://yabellini.netlify.app/" target="_blank" rel="noopener noreferrer">Yanina Bellini Saibene</a></h2>

I can't write anything about the people who influence my work in R without mentioning Yani. Anyone that uses R is likely aware of all the work behind the scenes and of Yani's approaches on how to teach, learn and collaborate. In late 2024 and early 2025 Yani gave some talks and demos about using LLMs for coding. I found this talk for R-Ladies+ Rome "[Using GitHub Copilot (and other LLMs) with R ](https://www.youtube.com/watch?v=MUc8PIsDHBU){:target="_blank"}" particularly useful, since it included timeless advice about the AI skill threat and how genAI use would play out in the classroom. I am personally quite impressed too with Yani's approach to teaching and grading in this new context.


<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/simon-couch.png" alt="Simon Couch" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://simonpcouch.com/" target="_blank" rel="noopener noreferrer">Simon Couch</a></h2>

This year I made a point of thanking Simon in person for all the work on the 'simonverse', which includes blog posts, packages, experimental work, and talks about LLM-assisted coding in R. Some relevant packages include [`chores`](https://cran.r-project.org/package=chores){:target="_blank"} (formerly `pal`), [`buggy`](https://github.com/simonpcouch/buggy){:target="_blank"}, [`streamy`](https://cran.r-project.org/package=streamy){:target="_blank"}, [`side`](https://github.com/simonpcouch/side){:target="_blank"}, [`gander`](https://cran.r-project.org/package=gander){:target="_blank"}, and other ongoing work ultimately leading to [`commons`](https://cran.r-project.org/package=commons){:target="_blank"} and the 2026 keynote with Sara Altman at Posit conf this year. Lots of cool logo designs too. I'm aware that many more people on the posit team did lots of work behind the scenes to create the machinery that powers current tools, but Simon's work happened early on and had the specific aim of showing R users in general all the possibilities to come.


<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/lazaro-alvarez.jpg" alt="Lazaro Alvarez" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://github.com/lazasaurus-ai" target="_blank" rel="noopener noreferrer">Lazaro Alvarez</a></h2>


Lázaro was very active during 2024-2025 bringing elements from early agentic workflows and enterprise tools from the LLM world to R. All of this months before these things became mainstream (in my opinion). The work included packages to stand in as Claude plugins and other emerging concepts for Agentic work which we take for granted nowadays. 

Some example packages here: 

[promptmanageR](https://github.com/lazasaurus-ai/promptmanageR){:target="_blank"}  
[documentoR](https://github.com/MDRCNY/documentoR){:target="_blank"}  
[routerchainR](https://github.com/lazasaurus-ai/routerchainR){:target="_blank"}  
[ralphloop](https://github.com/lazasaurus-ai/ralphloop){:target="_blank"}  

<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/chris-brown.jpg" alt="Chris Brown" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://www.seascapemodels.org/" target="_blank" rel="noopener noreferrer">Chris Brown</a></h2>

I've known Chris since we were both grad students and he has always been doing cool and novel work with code. In addition to impactful work on marine and coastal ecology, conservation, and fisheries research, Chris has always been very active on the LLM+R front. Early on (2023) and until present Chris has written and shared tutorials, papers, blog posts, workshops, and various other materials. 

I particularly like the [AI Assistants for Scientific Coding](https://www.seascapemodels.org/AI-assistants-for-scientific-coding/){:target="_blank"} Quarto book, and these rigorous papers: 
[Prompting large language models for quality ecological statistics](https://doi.org/10.1111/2041-210x.70267){:target="_blank"}
[Automating Ecological and Fisheries Modelling With Agentic AI](https://onlinelibrary.wiley.com/doi/full/10.1111/faf.70079){:target="_blank"}

Chris launched and brought me onboard the [Vita ex machina](https://vitaexmachina.substack.com/){:target="_blank"} blog on AI in environmental science and it's been a great experience.


<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/natalie-cooper.jpg" alt="Natalie Cooper" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://github.com/nhcooper123" target="_blank" rel="noopener noreferrer">Natalie Cooper</a></h2>

Natalie Cooper at the NHM in London showed great foresight when organizing workshops that ultimately led to this great paper from 2024:
[Harnessing large language models for coding, teaching and inclusion to empower research in ecology and evolution](https://besjournals.onlinelibrary.wiley.com/doi/10.1111/2041-210X.14325#){:target="_blank"}. This really shows how certain important players involved in teaching and running journals about ecology and evolution are being proactive about generative AI.

<h2 style="display: flex; align-items: center; gap: 0.65rem;"><img src="/assets/images/isabella-velasquez.jpg" alt="Isabella Velásquez" width="64" height="64" loading="lazy" style="border-radius: 50%; object-fit: cover; margin: 0;"><a href="https://ivelasq.rbind.io/" target="_blank" rel="noopener noreferrer">Isabella Velásquez</a></h2>

Isabella is always sharing relevant content about LLM tools for R as part of the Posit blogs and accounts, in talks for RLadies+ chapters, or just for fun. These materials include some of the clearest explanations for some relatively complex processes. She explained MCP and agent skills to me when I was completely lost, for which I'm thankful.

Some relevant talks and posts:

- [Skills 101 @ R in Pharma](https://www.youtube.com/watch?v=MphOm5LDhi8){:target="_blank"}
- [Connecting Python with LLMs](https://ivelasq.rbind.io/talk/connecting-python-with-llms/){:target="_blank"}
- [Can I use Skills with Posit Assistant for the RStudio IDE?](https://rworks.dev/posts/skills-in-rstudio-posit-assistant/){:target="_blank"}
- [Setting up local LLMs for R and Python](https://posit.co/blog/setting-up-local-llms-for-r-and-python){:target="_blank"}
