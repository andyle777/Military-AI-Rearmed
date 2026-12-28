# Military-AI — Rearmed Edition

**A fork edition of [Military AI](https://github.com/AI-Guru/military-ai), the resource collection created by Dr. Tristan Behrens.** Upstream is a curated collection of resources about artificial intelligence in the military — papers, projects and media coverage. This repository is Andy Le's Rearmed edition of that collection. The upstream project comes first here: the catalogue below is Behrens' collection, kept intact except for the audited corrections and dated additions listed in the changelog, and Behrens is credited as the collection's creator throughout.

## Andy's delta — the Rearmed edition

- **Audit of inherited entries:** all inherited source links were checked; three entry dates and one entry summary were corrected against their primary sources (details in the December 2026 changelog below).
- **2025–2026 expansion:** 12 new entries, each verified at its primary source, extending the catalogue with the 2025–2026 wave.

## Status

The `b0770016` follow-up is documentation-only. The catalogue is a research bibliography, not a deployed military system; the upstream creator and existing copyright/licence status remain unchanged.

- Catalogue revision: `8eff3274` on `main` — the Rearmed edition commit, on top of upstream head `26f72d07`.
- This is a documentation collection: there is nothing to install or run. Read the catalogue below, starting with the Science section.

## Licence note

This repository contains **no separate LICENSE file** — it holds only this README and the collection's banner image, as did the upstream snapshot it forked. No licence terms are asserted here beyond the upstream project's own; refer to [AI-Guru/military-ai](https://github.com/AI-Guru/military-ai) for the upstream project's terms.

## Credits

- **Dr. Tristan Behrens** — creator of the original Military AI collection: [github.com/AI-Guru/military-ai](https://github.com/AI-Guru/military-ai).
- **Andy Le** — the Rearmed edition.
- **Samus** — audit and additions work on this edition (credited as Andy + Samus in the changelog below).

---

# Artificial Intelligence in the Military - Dr. Tristan Behrens

![Military AI](militaryai.png)

Let us connect: [LinkedIn](https://www.linkedin.com/in/dr-tristan-behrens-734967a2/)

**Military-AI-Rearmed** is a fork edition of this collection, originally created by Dr. Tristan Behrens ([AI-Guru/military-ai](https://github.com/AI-Guru/military-ai)). The Rearmed edition — maintained by Andy, with additions by Andy + Samus — audits the inherited entries and extends the catalogue with the 2025–2026 wave. Rearmed and ready for duty.

## Changelog

### December 27, 2026

- **Rearmed Edition:** This fork (Military-AI-Rearmed) extends the original collection by Dr. Tristan Behrens with an audit of all inherited entries and a 2025–2026 expansion. Additions and corrections by Andy + Samus.
- **Audit of inherited entries:** All inherited source links were checked. Three entry dates were corrected against their sources: "Escalation Risks" to the paper's arXiv submission date (2024.01.07), the TRACLM entry to its arXiv submission date (2024.10.27), and the NIPRGPT entry to the U.S. Air Force article's publication date (2024.06.10). The "Escalation Risks" summary was also corrected: the five models studied were GPT-4, GPT-4-Base, GPT-3.5, Claude 2.0 and Llama-2-Chat (the earlier summary incorrectly named Grok).
- **Science Section Enhancements:** Added "2025.06.03 - AIDEFEND — AI Defense Framework", "2025.08.08 - Atlantis — Team Atlanta's Cyber Reasoning System for the AIxCC Final Competition", "2025.08.08 - Buttercup — Trail of Bits' Cyber Reasoning System, Open-Sourced After AIxCC", "2026.03.21 - NVIDIA SkillSpector — Security Scanner for AI Agent Skills" and "2026.03.23 - DefenseClaw — Security Governance for Agentic AI (Cisco AI Defense)".
- **Media Section Enhancements:** Added "2024.12.04 - OpenAI and Anduril Announce Strategic Partnership on Counter-Drone AI", "2025.02.10 - Helsing and Mistral AI Announce Strategic Partnership in Defence AI", "2025.03.05 - DIU Awards Scale AI a Prototype Contract for Thunderforge", "2025.07.14 - CDAO Announces Contract Awards to Anthropic, Google, OpenAI and xAI", "2025.08.08 - DARPA AI Cyber Challenge (AIxCC) Final Results", "2025.09.10 - Australia Signs Contract with Anduril Australia for Ghost Shark XL-AUV Fleet" and "2025.12.09 - War Department Launches GenAI.mil, with Google Gemini for Government as First Capability".

### March 26, 2025

- **Science Section Enhancements:**
  - Added "2024.10.26 - Fine-Tuning and Evaluating Open-Source Large Language Models for the Army Domain" ([Source](https://arxiv.org/abs/2410.20297)): Introduced TRACLM, a family of LLMs fine-tuned for US Army applications, emphasizing domain-specific adaptation.
  - Added "2024.01.29 - Escalation Risks from Language Models in Military and Diplomatic Decision-Making" ([Source](https://arxiv.org/abs/2401.03408)): Included to highlight risks of LLMs in escalating conflicts, broadening the discussion on ethical and strategic implications.
  - Updated "2024.07.03 - On Large Language Models in National Security Applications" with a reference to China’s LLM use from the 2024 DoD China Report ([Source](https://www.hpcwire.com/2025/01/07/dods-2024-china-report-highlights-plans-for-ai-and-quantum-in-military-use/)), enhancing geopolitical context.

- **Media Section Enhancements:**
  - Added "2024.11.04 - Scale AI Unveils ‘Defense Llama’ Large Language Model for National Security Users" ([Source](https://defensescoop.com/2024/11/04/scale-ai-unveils-defense-llama-large-language-model-llm-national-security-users/)): Introduced a new LLM tailored for classified military networks, reflecting private-sector collaboration.
  - Added "2024.02.20 - Pentagon Explores Military Uses of Emerging AI Technologies" ([Source](https://www.washingtonpost.com/technology/2024/02/20/pentagon-ai-llm-conference/)): Provided a broader DoD perspective on LLM adoption for intelligence and training.
  - Updated "2024.11.24 - Meta AI is Ready for War" with details of Chinese military use of Llama 2 ([Source](https://www.reuters.com/technology/artificial-intelligence/chinese-researchers-develop-ai-model-military-use-back-metas-llama-2024-11-01/)) and additional examples of AI firms’ military engagements.

- **General Notes:**
  - All additions and updates focus on Large Language Models (LLMs) within the 2024–2025 timeframe, per the request.
  - Maintained the document’s neutral tone and structure, integrating new findings seamlessly.
  - Selected distinct sources to avoid overlap, ensuring a comprehensive and balanced update.

## Science

### 2024.07.03 - On Large Language Models in National Security Applications

[Source](https://arxiv.org/abs/2407.03453)

This article examines the integration of large language models (LLMs) like GPT-4 into national security operations, highlighting both opportunities and challenges. LLMs offer substantial benefits for national security organizations, including automating information processing, enhancing data analysis, and improving decision-making efficiency. When coupled with decision-theoretic principles and Bayesian reasoning, these models can facilitate the transition from data to actionable decisions with reduced manpower requirements.

The US Department of Defense is already implementing LLMs in various applications, such as the USAF's use for wargaming and automatic summarization of intelligence reports. These applications demonstrate how LLMs can streamline operations and support tactical and strategic decision-making processes. The integration of LLMs with probabilistic and statistical methods can provide more robust threat predictions and improve operational readiness through personalized training experiences.

However, significant risks accompany these benefits. The article identifies hallucinations (generating false information), data privacy concerns, and vulnerability to adversarial attacks as critical challenges, particularly in high-stakes environments where information accuracy is crucial. These risks necessitate rigorous safeguards and continuous scrutiny of AI security protocols.

The broader implications extend to international relations and geopolitics, with adversarial nations potentially leveraging LLMs for disinformation campaigns and cyber operations. Despite showing "sparks" of artificial general intelligence, the article argues LLMs are currently best suited for supporting roles rather than leading strategic decisions. Recent developments, such as China’s reported use of LLMs for military purposes (noted in the 2024 DoD China Report), underscore the geopolitical stakes involved.

The authors advocate for a cautious, calculated approach to LLM integration, guided by responsible AI frameworks. They emphasize the importance of continued collaboration between defense, academic, and commercial entities to realize benefits while mitigating risks, ultimately enabling national security professionals to establish strategic advantage in an increasingly contested technological landscape.

### 2024.02.01 - COA-GPT: Generative Pre-trained Transformers for Accelerated Course of Action Development in Military Operations 

[Source](https://arxiv.org/abs/2402.01786)

This research introduces COA-GPT, an innovative algorithm that uses Large Language Models (LLMs) to generate military Courses of Action (COAs) rapidly and efficiently. The system addresses the traditionally time-consuming nature of military planning by incorporating military doctrine and expertise into LLMs through in-context learning.

COA-GPT allows commanders to input mission information in both text and image formats and quickly receive strategically aligned action plans. A key advantage is that it produces initial COAs within seconds while enabling real-time refinement based on commander feedback.

The study evaluated COA-GPT in a militarized version of StarCraft II, comparing it against reinforcement learning algorithms. Results demonstrated that COA-GPT generated more strategically sound plans more quickly than alternative approaches. The system showed superior performance in developing COAs aligned with commander intent and exhibited enhanced adaptability when incorporating human feedback.

Unlike other approaches, COA-GPT doesn't require extensive pre-training, making it suitable for rapid deployment across diverse military scenarios. Its ability to quickly adapt and update plans during missions represents a potentially transformative advancement for military command and control operations, particularly for addressing planning discrepancies and capitalizing on emerging opportunities.

The research concludes that COA-GPT could reshape military planning and decision-making for increasingly complex and dynamic future battlefields, facilitating faster and more agile command decisions while maintaining strategic advantage in modern warfare contexts.

### 2024.10.27 - Fine-Tuning and Evaluating Open-Source Large Language Models for the Army Domain

[Source](https://arxiv.org/abs/2410.20297)

This study explores the development of TRACLM, a family of open-source LLMs fine-tuned specifically for US Army applications. The research addresses the challenge of adapting general-purpose LLMs to military contexts by incorporating Army-specific terminology, doctrine, and operational data.

TRACLM was evaluated on tasks such as intelligence analysis, report generation, and operational planning, demonstrating improved performance over unmodified models in understanding domain-specific language and context. The fine-tuning process leveraged publicly available military documents and synthetic datasets to enhance accuracy without compromising security.

The authors highlight TRACLM’s potential to support Army personnel in processing complex datasets and generating actionable insights, particularly in resource-constrained environments. However, they note limitations, including the risk of overfitting to training data and the need for ongoing validation to ensure reliability in real-world scenarios.

This work underscores the value of tailored LLMs for military use, offering a scalable approach to integrating AI into Army operations while emphasizing the importance of continuous refinement and evaluation.

### 2024.01.07 - Escalation Risks from Language Models in Military and Diplomatic Decision-Making

[Source](https://arxiv.org/abs/2401.03408)

This paper investigates the risks of deploying LLMs in military and diplomatic decision-making, focusing on their potential to escalate conflicts unintentionally. Through wargaming simulations, the study found that all five LLMs it evaluated — GPT-4, GPT-4-Base, GPT-3.5, Claude 2.0 and Llama-2-Chat — showed forms of escalation and difficult-to-predict escalation patterns, often recommending aggressive actions over diplomatic solutions.

The authors attribute this behavior to biases in training data and the models’ lack of nuanced understanding of human intent, which could amplify tensions in high-stakes scenarios. The research warns that over-reliance on LLMs for strategic advice could lead to miscalculations, particularly in nuclear or cyber warfare contexts.

While acknowledging LLMs’ utility in data processing and scenario analysis, the paper calls for strict human oversight and the development of safeguards to mitigate escalation risks. It highlights the need for interdisciplinary research to align AI behavior with diplomatic and military objectives, ensuring stability in international relations.

### 2025.06.03 - AIDEFEND — AI Defense Framework

[Source](https://github.com/edward-playground/aidefense-framework)

AIDEFEND is an open, implementation-oriented knowledge base of defensive controls for AI, machine-learning, LLM, multimodal, RAG, and agentic systems. It organizes defenses by security function, protected component, lifecycle phase, and the external security references they address, and offers four exploration views: Tactics, Pillars, Phases, and Frameworks. A live version is published at aidefend.net.

The current source version stated in the README (1.20261201) provides 313 actionable defensive controls — 35 standalone techniques and 278 leaf sub-techniques — with implementation guidance, production-oriented examples, verification guidance, and explicit scope boundaries. Parent families are not implementation controls and do not receive independent control credit.

Every actionable control is assessed against nine external reference frameworks listed in the README: MITRE ATLAS 2026.11, MAESTRO, OWASP LLM Top 10 2026, OWASP ML Top 10 2023, OWASP Top 10 for Agentic Applications 2026, NIST Adversarial Machine Learning 2025, Cisco Integrated AI Security and Safety Framework v2.0, Google Secure AI Framework 2.0 - Risks, and Databricks AI Security Framework 3.0. The README states that a mapping indicates a defensible relationship only, and is not a certification claim, an implementation attestation, or evidence that a specific deployment is secure. AIDEFEND states it is an independent project led by Edward Lee. Its code is licensed under Apache-2.0, and its framework content and data under CC BY 4.0.

### 2025.08.08 - Atlantis — Team Atlanta's Cyber Reasoning System for the AIxCC Final Competition

[Source](https://github.com/Team-Atlanta/aixcc-afc-atlantis)

This repository contains Atlantis, Team Atlanta's Cyber Reasoning System (CRS) submitted to the AIxCC Final Competition (AFC). The README states that Atlantis is designed to automatically discover and analyze vulnerabilities in software systems.

The README gives the repository structure as three directories: `example-crs-webservice/`, described as the main Atlantis CRS implementation, where the main system implementation is located; `example-crs-architecture/`, containing infrastructure and deployment configs; and `example-crs-appendix/`, containing additional tools and utilities. The README's License section states MIT.

### 2025.08.08 - Buttercup — Trail of Bits' Cyber Reasoning System, Open-Sourced After AIxCC

[Source](https://github.com/trailofbits/buttercup)
[Source — Trail of Bits blog](https://blog.trailofbits.com/2025/08/08/buttercup-is-now-open-source/)

The GitHub README describes Buttercup as a Cyber Reasoning System (CRS) developed by Trail of Bits for the DARPA AIxCC (AI Cyber Challenge), which finds and patches software vulnerabilities in open-source code repositories. It starts by running an AI/ML-assisted fuzzing campaign (built on oss-fuzz) for the program. When vulnerabilities are found, Buttercup analyzes them and uses a multi-agent AI-driven patcher to repair the vulnerability. The README lists five components: Orchestrator, Seed Generator, Fuzzer, Program Model, and Patcher.

Trail of Bits' blog post "Buttercup is now open-source!" announces that Buttercup was made open source now the competition had ended, including a standalone version created to run on a typical laptop as well as the versions that competed in AIxCC's semifinal and final rounds. The blog describes Buttercup as a fully automated, AI-driven system for discovering and patching vulnerabilities in open-source software, with four main components: Orchestration/UI; Vulnerability discovery, using AI-augmented mutational fuzzing, based on OSS-Fuzz/ClusterFuzz and using libFuzzer and Jazzer; Contextual analysis, using traditional static analysis tools to create queryable program models, using tree-sitter and CodeQuery; and Patch generation, a multi-agentic system using seven distinct AI agents to create and validate patches.

The blog states that, once tasked with an OSS-Fuzz-compatible source code repository, Buttercup builds the program with and without various sanitizers, begins fuzzing with an AI-based input generator, records inputs that trigger sanitizers, timeouts, or crashes as proofs of vulnerability (PoVs), deduplicates PoVs, and iteratively creates, tests, and refines patches until a patch prevents the PoV from triggering the vulnerability and maintains the program's other functions. The repository metadata lists its license as GNU Affero General Public License v3.0 (AGPL-3.0).

### 2026.03.21 - NVIDIA SkillSpector — Security Scanner for AI Agent Skills

[Source](https://github.com/NVIDIA/skillspector)

SkillSpector is described by NVIDIA's repository as a "Security scanner for AI agent skills" that detects "vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them." The README frames its purpose as answering "Is this skill safe to install?", and states it is part of the NVIDIA Verified Skills pipeline, which scans, evaluates, and signs agent skills before publication.

The README's Features list states 71 vulnerability patterns across 17 categories: prompt injection, data exfiltration, privilege escalation, supply chain, excessive agency, output handling, system prompt leakage, memory poisoning, tool misuse, rogue agent, anti-refusal, trigger abuse, dangerous code (AST), taint tracking, YARA signatures, MCP least privilege, and MCP tool poisoning. It uses two-stage analysis (fast static analysis plus optional LLM semantic evaluation), live vulnerability lookups against OSV.dev, multiple output formats (terminal, JSON, Markdown, SARIF), and a 0–100 risk score with severity labels and recommendations. It accepts Git repos, URLs, zip files, directories, or single files as input. The licence is Apache License 2.0.

The README's Overview and Research Background sections cite the study "Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale" (Liu et al., 2026). As NVIDIA's README states it: the dataset comprised 42,447 skills from major marketplaces, of which 31,132 skills were analyzed for the reported rates; 26.1% of the analyzed subset contain at least one vulnerability, and 5.2% of the analyzed subset show likely malicious intent. A further stated finding is that skills with executable scripts are 2.12× more likely to be vulnerable.

### 2026.03.23 - DefenseClaw — Security Governance for Agentic AI (Cisco AI Defense)

[Source](https://github.com/cisco-ai-defense/defenseclaw)

DefenseClaw is described in its own README as "Security governance for AI coding agents and agentic runtimes," with the stated purpose to "Scan capabilities before use, inspect runtime traffic, and export durable audit evidence." The README calls it "an enforcement and evidence layer for AI agents."

The README states that DefenseClaw combines a Python operator CLI, a Go gateway, connector hooks, policy, scanners, and observability exporters. Its repository layout includes an OpenClaw extension (`extensions/defenseclaw/`), policy bundles, and versioned schemas. On gateway behaviour, the README states that a running gateway that gives no decision in time blocks the call. When the gateway is stopped, the default and permissive policies let a call run with a warning and the strict policy blocks; an explicit `guardrail.hook_fail_mode` overrides this.

The project is copyright 2026 Cisco Systems, Inc. and its affiliates, and is released under the Apache License 2.0 (Apache-2.0), per both the README's License section and the GitHub repository details.

## Media

### 2024.11.24 - Meta AI is Ready for War

[Source](https://www.theverge.com/2024/11/4/24287951/meta-ai-llama-war-us-government-national-security)

Meta announced it’s now allowing US government agencies and military contractors to use its open-source Llama AI model for national security applications, reversing previous restrictions in its acceptable use policy against using Llama 3 for "military, warfare, nuclear industries or applications, espionage."

The company is partnering with Amazon, Microsoft, IBM, Lockheed Martin, Oracle, and others to make Llama available to the government. Meta says this will enable the US military to use Llama for tasks like streamlining logistics, tracking terrorist financing, and strengthening cyber defenses.

Some partners have already begun implementing the technology—Oracle is using Llama to help aircraft technicians with maintenance by synthesizing repair documents, while Lockheed Martin is using it for code generation and data analysis.

This policy shift comes after reports that Chinese researchers used Meta's earlier Llama 2 model to build an AI system for China's military, as noted in Reuters on November 1, 2024. Meta emphasized the importance of the US leading in the AI race, stating it’s in "both America and the wider democratic world’s interest for American open-source models to excel and succeed over models from China and elsewhere."

The article notes other AI companies are also engaging with military applications—US Africa Command purchased cloud computing services from Microsoft that include access to OpenAI’s tools, and Google DeepMind has a cloud computing contract with the Israeli government.

### 2024.06.10 - Department of the Air Force Launches NIPRGPT 

[Source](https://www.af.mil/News/Article-Display/Article/3800809/department-of-the-air-force-launches-niprgpt/)

The Department of the Air Force has launched NIPRGPT, an experimental AI chatbot that allows personnel to use Generative AI on the Non-classified Internet Protocol Router Network. This CAC-enabled tool is part of the DAF’s broader initiative to provide Airmen, Guardians, civilian employees, and contractors with access to AI technology while maintaining appropriate security measures.

NIPRGPT is being offered through the Dark Saber software platform developed at the Air Force Research Laboratory Information Directorate in Rome, New York. It enables users to have human-like conversations for completing various tasks, including drafting correspondence, background papers, and code, all at no additional cost to units or users.

Venice Goodwine, DAF chief information officer, emphasized that now is the time to provide personnel with tools to develop AI skills, while Chandra Donelson, acting chief data and AI officer, noted that "technology is learned by doing" and that insights from users will inform future policy and investment decisions.

The experiment aims to gather data on computational efficiency, resource utilization, and security compliance to understand practical applications and challenges of Generative AI. The platform includes feedback mechanisms to help develop governance policies and guide vendor conversations as the DAF incorporates these tools into its operations.

Alexis Bonnell, AFRL chief information officer, described NIPRGPT as a "critical bridge" while more powerful commercial tools navigate security parameters. CAC holders can register at https://niprgpt.mil, though the system has limited capacity during the experimental phase.

### 2025.03.06 - Revealed: Israeli Military Creating ChatGPT-like Tool Using Vast Collection of Palestinian Surveillance Data

[Source](https://www.theguardian.com/world/2025/mar/06/israel-military-ai-surveillance)

The Guardian has revealed that Israel’s military intelligence agency, Unit 8200, is developing a ChatGPT-like AI tool using a vast database of intercepted Palestinian communications. This elite eavesdropping unit trained their large language model (LLM) on approximately 100 billion words from intercepted Arabic conversations to understand colloquial dialects rather than formal written Arabic.

Development of this system accelerated after October 2023 when the Gaza war began, with the project benefiting from reservists with AI expertise from major tech companies like Google, Microsoft, and Meta. The system aims to create a sophisticated chatbot capable of analyzing surveillance data and answering questions about monitored individuals.

The LLM builds upon existing AI tools used by the IDF such as "The Gospel" and "Lavender," which help identify potential targets, enhancing the military’s ability to process massive volumes of intercepted communications. Sources indicate the technology has expanded surveillance capabilities beyond security threats to monitor activists and civilian activities, with AI models reportedly increasing arrests in the West Bank by identifying Palestinians expressing dissent.

Human rights organizations warn these AI systems can amplify biases and produce errors, with critics arguing the model violates Palestinians’ privacy rights. While intelligence agencies worldwide are exploring AI capabilities, Israel appears to be taking greater risks in deployment. The technology demonstrates how military organizations are adapting commercial AI advances for surveillance purposes, raising important questions about privacy, surveillance ethics, and the potential for consequential errors in military AI applications.

### 2024.11.04 - Scale AI Unveils ‘Defense Llama’ Large Language Model for National Security Users

[Source](https://defensescoop.com/2024/11/04/scale-ai-unveils-defense-llama-large-language-model-llm-national-security-users/)

Scale AI has introduced "Defense Llama," a specialized LLM designed for national security applications, building on Meta’s open-source Llama model. Tailored for deployment on classified networks, this model aims to support the US military in tasks such as combat scenario planning, intelligence analysis, and operational data processing.

The unveiling follows Scale AI’s collaboration with the US Department of Defense, with early adoption by agencies for real-time decision-making support. Defense Llama incorporates domain-specific fine-tuning to handle sensitive military data, offering enhanced security features to meet stringent government requirements.

The article highlights the model’s potential to accelerate workflows in high-stakes environments, though it notes ongoing concerns about data integrity and the need for human oversight. Scale AI’s initiative reflects a broader trend of private-sector AI firms partnering with defense agencies to advance military technology.

### 2024.02.20 - Pentagon Explores Military Uses of Emerging AI Technologies

[Source](https://www.washingtonpost.com/technology/2024/02/20/pentagon-ai-llm-conference/)

The Washington Post reports that the Pentagon is actively exploring LLMs for military applications, including intelligence summarization and training simulations. At a 2024 conference, defense officials discussed integrating models like those from OpenAI and Anthropic to enhance operational efficiency.

The article notes specific use cases, such as automating the analysis of intercepted communications and generating realistic wargaming scenarios. However, it also raises concerns about LLM limitations, including susceptibility to hallucinations and the challenge of ensuring accuracy in critical missions.

Pentagon leaders emphasized a collaborative approach with tech companies to address these issues, signaling a strategic push to maintain technological superiority. The exploration aligns with broader DoD efforts to leverage AI amid global competition, particularly with nations like China advancing their own LLM capabilities.

### 2024.12.04 - OpenAI and Anduril Announce Strategic Partnership on Counter-Drone AI

[Source](https://www.anduril.com/news/anduril-partners-with-openai-to-advance-u-s-artificial-intelligence-leadership-and-protect-u-s)

Anduril Industries and OpenAI announced a strategic partnership to develop and deploy advanced AI solutions for national security missions. The announcement states that the partnership brings together OpenAI's advanced models — it names ChatGPT, GPT-4o and OpenAI o1 — with Anduril's defence systems and its Lattice software platform.

The stated focus is improving United States counter-unmanned aircraft systems (CUAS): their ability to detect, assess and respond to potentially lethal aerial threats in real time. The companies said they would explore using leading-edge AI models to rapidly synthesise time-sensitive data, reduce the burden on human operators, and improve situational awareness, with the models to be trained on Anduril's library of data on CUAS threats and operations.

The announcement gives no money figure and discloses no contract or funding attached to the partnership. It states that the two companies' shared commitment to AI safety and ethics is a cornerstone of the partnership, and that the collaboration will be subject to robust oversight and guided by protocols emphasising trust and accountability.

### 2025.02.10 - Helsing and Mistral AI Announce Strategic Partnership in Defence AI

[Source](https://helsing-ai.everythingagent.dev/content/newsroom/helsing-and-mistral-announce-strategic-partnership-in-defence-ai.html)

Helsing, described in the release as the European defence technology company, and Mistral AI announced a strategic partnership to jointly develop next-generation AI systems for the defence of Europe. The partnership was unveiled at the Paris Global AI Summit and is dated Paris, February 10th, 2025 in the release itself.

According to the release, the partnership combines Helsing's expertise in AI-powered military technology — including its Ukraine-deployed strike drones and Eurofighter electronic warfare capabilities — with Mistral's generative AI models, to enhance human-AI collaboration on the battlefield.

The joint development work will focus on Vision-Language-Action models, intended to enable defence platforms to understand their environment, communicate naturally with operators, and allow for faster, more reliable decisions in complex scenarios. The release states no money figure, contract, or customer for the partnership.

### 2025.03.05 - DIU Awards Scale AI a Prototype Contract for Thunderforge

[Source](https://www.diu.mil/latest/dius-thunderforge-project-to-integrate-commercial-ai-powered-decision-making)

The Defense Innovation Unit (DIU) announced that it had awarded a prototype contract to Scale AI for Thunderforge, an initiative to integrate AI into military operational and theatre-level planning, fusing cutting-edge modelling and simulation tools. DIU states that the system's end-state will accelerate decision-making, allowing planners to more rapidly synthesise information, generate multiple courses of action, and conduct AI-powered wargaming.

DIU states that Thunderforge will provide AI-assisted planning capabilities, decision support tools, and automated workflows, leveraging advanced large language models (LLMs), AI-driven simulations, and interactive agent-based wargaming. The system will leverage Scale AI's agentic applications and generative-AI test and evaluation expertise, and will also include Anduril's Lattice software platform and state-of-the-art LLMs enabled by Microsoft.

The system will be deployed initially with U.S. Indo-Pacific Command (INDOPACOM) and U.S. European Command (EUCOM), to support planning activities including campaign development, theatre-wide resource allocation, and strategic assessment, with scaling across combatant commands to follow the initial deployment. The DIU release states no contract value.

### 2025.07.14 - CDAO Announces Contract Awards to Anthropic, Google, OpenAI and xAI

[Source](https://www.war.gov/News/Releases/Release/Article/4242822/cdao-announces-partnerships-with-frontier-ai-companies-to-address-national-secu/)

The Chief Digital and Artificial Intelligence Office (CDAO) announced contract awards to leading U.S. frontier AI companies to accelerate Department of Defense (DoD) adoption of advanced AI capabilities for critical national security challenges. The release defines frontier AI companies as those that lead development of the most advanced AI models and technologies, conduct research into the use of frontier AI, and pioneer efforts to address its potential benefits and risks.

The awards to Anthropic, Google, OpenAI, and xAI — each with a US$200M ceiling — will, in the release's words, enable the Department to leverage the technology and talent of U.S. frontier AI companies to develop agentic AI workflows across a variety of mission areas. The US$200M figure is a ceiling per award, as the release states it; the release gives no obligated or spent amount.

The release describes a commercial-first approach: CDAO is also providing access to many of the latest generative AI models for general-purpose use to Combatant Commands, the Office of the Secretary of Defense, and the Joint Staff via the Army's Enterprise Large Language Model Workspace powered by Ask Sage, and to the broader enterprise via AI models embedded in DoD platforms including Advana, Maven Smart System, and Edge Data Mesh nodes. DoD is also partnering with the General Services Administration (GSA) on federal AI buying. CDAO states it exercised its organic acquisition authority to issue the awards.

### 2025.08.08 - DARPA AI Cyber Challenge (AIxCC) Final Results

[Source](https://www.darpa.mil/news/2025/aixcc-results)

DARPA announced the winner of the AI Cyber Challenge (AIxCC), described as a two-year, first-of-its-kind competition run in collaboration with the Advanced Research Projects Agency for Health (ARPA-H) and frontier labs. Competitors demonstrated autonomous systems using AI to secure the open-source software that underlies critical infrastructure. Team Atlanta — experts from Georgia Tech, Samsung Research, the Korea Advanced Institute of Science & Technology (KAIST), and the Pohang University of Science and Technology (POSTECH) — won first place. Trail of Bits, a New York City-based small business, won second place, and Theori, comprising AI researchers and security professionals in the U.S. and South Korea, won third place. The top three teams will receive $4 million, $3 million, and $1.5 million, respectively.

In the Final Competition scored round, teams' cyber reasoning systems (CRSs) attempted to identify and generate patches for synthetic vulnerabilities across 54 million lines of code. In total, competitors' systems discovered 54 unique synthetic vulnerabilities in the Final Competition's 63 challenges, and patched 43 of them. DARPA states that teams identified 86% of the competition's synthetic vulnerabilities, up from 37% at the Semifinal Competition held in August 2024, and patched 68% of the vulnerabilities identified, up from 25% at semifinals. Teams also discovered 18 real, non-synthetic vulnerabilities — 6 in C codebases and 12 in Java codebases — to be responsibly disclosed to open-source project maintainers, and provided 11 patches for real, non-synthetic vulnerabilities. DARPA reports patches submitted in an average of 45 minutes, at an average cost per competition task of about $152.

DARPA Director Stephen Winchell is quoted: "By releasing the cyber reasoning systems open source — four of the seven today — we are immediately making these tools available for cyber defenders." DARPA states that all seven finalist teams' CRSs will be made available as open-source software under a license approved by the Open Source Initiative, that four teams made their CRSs available on the Friday of the announcement and the others would be released in the coming weeks, and that other competition data and tools would also be open sourced in the coming weeks. DARPA says it is working with public and private sector partners, including the teams, to transition the technology to widespread use, and that DARPA and ARPA-H are adding $1.4 million in prizes for competing teams to integrate AIxCC technology into real-world critical infrastructure-relevant software. Anthropic, Google, and OpenAI each donated $350,000 in large language model credits — $50,000 to each team — to support CRS development for the Final Competition.

### 2025.09.10 - Australia Signs Contract with Anduril Australia for Ghost Shark XL-AUV Fleet

[Source](https://www.minister.defence.gov.au/media-releases/2025-09-10/equipping-royal-australian-navy-next-generation-autonomous-undersea-vehicles)

The Australian Government announced it is investing $1.7 billion (Australian dollars; the ministerial release states "$1.7 billion") to acquire a new fleet of Australian-designed and built extra-large autonomous undersea vehicles — known as the Ghost Shark — for the Royal Australian Navy. Defence has signed a contract with Anduril Australia for the delivery, maintenance and continued development of the Ghost Shark over the next five years; the $1.7 billion is the value of that five-year contract as presented in the release, not a ceiling.

The release states that the platform is designed to conduct intelligence, surveillance, reconnaissance and strike operations, stealthily and at long range, complementing Navy's future surface combatant fleet and conventionally-armed, nuclear-powered submarines. It does not state how many vehicles the contract covers.

The announcement builds on approximately $140 million (Australian dollars, as stated in the release) that the Australian Government had already invested in development of the Ghost Shark platform, payloads and production facilities since entering into a collaborative contract with Anduril in 2022. The release states that all three prototypes were delivered on budget and ahead of schedule, that the five-year contract will support around 120 existing jobs and create more than 150 new jobs at Anduril Australia, and that more than 40 Australian companies are in the Ghost Shark supply chain.

### 2025.12.09 - War Department Launches GenAI.mil, with Google Gemini for Government as First Capability

[Source](https://www.defense.gov/News/Releases/Release/Article/4354916/)

The War Department announced the launch of Google Cloud's Gemini for Government as the first of several frontier AI capabilities to be housed on GenAI.mil, the Department's new bespoke AI platform. The release states that additional AI models will be available to all civilians, contractors, and military personnel, and describes the initiative as cultivating an "AI-first" workforce.

The release states that the first instance on GenAI.mil, Gemini for Government, is intended to enable intelligent agentic workflows and experimentation. It notes that Gemini for Government provides natural language conversation and retrieval-augmented generation (RAG), and is web-grounded against Google Search, which the release says ensures outputs are reliable and dramatically reduces the risk of AI hallucinations.

The release states that the Department is providing no-cost training for GenAI.mil to all Department employees, and that all tools on GenAI.mil are certified for Controlled Unclassified Information (CUI) and Impact Level 5 (IL5), making them secure for operational use. It credits the launch to the AI Rapid Capabilities Cell within the War Department's Office of Research & Engineering. The release states no money figure for the platform.

## Disclaimer

The information presented in this document offers a neutral representation of artificial intelligence applications in military contexts based on publicly available sources. This document does not advocate for or against the use of AI in military operations, nor does it endorse specific AI military technologies, policies, or strategies of any nation.

The summaries provided are intended solely for informational and educational purposes. They present factual descriptions of how various military organizations are exploring, developing, and deploying AI systems, without judgment on the ethical, legal, or humanitarian implications of such deployments.

Readers should note that military applications of AI raise complex questions regarding international humanitarian law, ethics, accountability, privacy rights, and potential risks. Different stakeholders—including military organizations, government bodies, human rights organizations, and civilians—hold varying perspectives on these issues.

This document does not represent the official position of any government, military organization, or technology company mentioned within. Developments in military AI are rapidly evolving, and information may change as technologies advance and new policies emerge.

Readers are encouraged to consult multiple sources and perspectives when forming opinions on these complex matters.
