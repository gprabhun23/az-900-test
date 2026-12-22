# AI-901 Part 01 — Responsible AI, Generative AI Models, and Configuration (Skill Group 1: Identify AI Concepts and Capabilities, 40–45%)

**Covers:** the six responsible AI principles · how generative AI models work · choosing a model · deployment options and configuration parameters

---

## 1.1 Responsible AI Principles (Overview)

**Q2001.** What is responsible AI?
**A:** Designing, building, and using AI so it is fair, safe, private, inclusive, transparent, and accountable.

**Q2002.** Name the six Microsoft responsible AI principles.
**A:** Fairness, reliability and safety, privacy and security, inclusiveness, transparency, and accountability.

**Q2003.** Which two principles are sometimes called the foundational principles that support the others?
**A:** Transparency and accountability.

**Q2004.** Why does responsible AI matter even for a simple chatbot?
**A:** AI can affect people's opportunities, safety, and privacy, so risks must be managed from the start.

**Q2005.** Who is responsible for how an AI system is used?
**A:** The people and organizations that build and deploy it, not the model.

**Q2006.** Does using a cloud AI service remove your responsibility for responsible AI?
**A:** No. The provider offers tools and safeguards, but you remain responsible for your solution.

**Q2007.** What is a harm assessment?
**A:** Identifying who could be hurt by an AI system and how, before release.

**Q2008.** What does "human in the loop" mean?
**A:** A person reviews or approves AI outputs or decisions, especially for high-impact cases.

---

## 1.2 Fairness

**Q2009.** What does the fairness principle say?
**A:** AI systems should treat all people fairly and avoid affecting similar groups in different ways.

**Q2010.** What is bias in AI?
**A:** A systematic skew in data or models that leads to unfair outcomes for some groups.

**Q2011.** Where does AI bias often come from?
**A:** The training data, which may be unrepresentative or reflect past human prejudice.

**Q2012.** A loan model approves far fewer applications from one group with similar finances. Which principle is at risk?
**A:** Fairness.

**Q2013.** A resume screening model favors one gender because of historical hiring data. Which principle?
**A:** Fairness.

**Q2014.** Name a way to reduce unfairness in a model.
**A:** Use diverse, representative training data and test results across demographic groups.

**Q2015.** What is a fairness assessment?
**A:** Measuring whether a model performs equally well for different groups.

**Q2016.** Does removing a sensitive column such as gender always remove bias?
**A:** No. Other features can act as proxies for it.

---

## 1.3 Reliability and Safety

**Q2017.** What does the reliability and safety principle say?
**A:** AI systems should perform reliably and safely, including under unexpected conditions.

**Q2018.** A self-driving feature misreads a sign in heavy rain. Which principle is at risk?
**A:** Reliability and safety.

**Q2019.** Why must AI be tested before release?
**A:** To find errors and failure modes that could cause harm.

**Q2020.** Name a way to improve reliability.
**A:** Rigorous testing, monitoring in production, and fallback behavior when the model is unsure.

**Q2021.** What are guardrails or content filters?
**A:** Controls that detect and block harmful or unwanted inputs and outputs.

**Q2022.** What is a hallucination?
**A:** When a generative model produces confident-sounding output that is false or made up.

**Q2023.** Which principle covers a chatbot giving dangerous medical advice?
**A:** Reliability and safety.

**Q2024.** What is red teaming?
**A:** Deliberately attacking or probing an AI system to find weaknesses and harmful behavior.

---

## 1.4 Privacy and Security

**Q2025.** What does the privacy and security principle say?
**A:** AI systems should be secure and respect privacy, protecting personal and confidential data.

**Q2026.** A model memorizes and reveals a customer's address from its training data. Which principle?
**A:** Privacy and security.

**Q2027.** Name a way to protect privacy in AI.
**A:** Minimize data collected, anonymize or mask personal data, get consent, and control access.

**Q2028.** What is PII?
**A:** Personally identifiable information, such as a name, address, or ID number.

**Q2029.** What is prompt injection?
**A:** An attack where crafted input tries to override a model's instructions or leak data.

**Q2030.** Should secrets and API keys be placed in a prompt?
**A:** No.

**Q2031.** Why does access control matter for AI apps?
**A:** To make sure users only see data they are allowed to see.

---

## 1.5 Inclusiveness

**Q2032.** What does the inclusiveness principle say?
**A:** AI should empower everyone and engage people, including those with disabilities.

**Q2033.** A voice assistant fails to understand people with certain accents. Which principle?
**A:** Inclusiveness (and fairness).

**Q2034.** Give an example of an inclusive AI feature.
**A:** Captions and speech-to-text for deaf users, or image descriptions for blind users.

**Q2035.** How can teams improve inclusiveness?
**A:** Involve diverse users in design and test with people of varied abilities and backgrounds.

**Q2036.** A face detection tool works poorly for darker skin tones. Which principles are at risk?
**A:** Fairness and inclusiveness.

---

## 1.6 Transparency

**Q2037.** What does the transparency principle say?
**A:** People should understand how AI systems work, what they can and cannot do, and why they give results.

**Q2038.** Why should users know they are talking to an AI?
**A:** So they can judge its answers appropriately and make informed choices.

**Q2039.** What is explainability?
**A:** Being able to describe why a model produced a particular result.

**Q2040.** Name a transparency practice.
**A:** Documenting a model's limits and intended use, and telling users when content is AI-generated.

**Q2041.** A bank cannot explain why a model rejected a loan. Which principle?
**A:** Transparency.

**Q2042.** What is a model card or transparency note?
**A:** A document describing a model's purpose, performance, limits, and risks.

**Q2043.** Should AI-generated content be labeled?
**A:** Yes, labeling supports transparency.

---

## 1.7 Accountability

**Q2044.** What does the accountability principle say?
**A:** People must be accountable for AI systems and their outcomes.

**Q2045.** Who is accountable when an AI system causes harm?
**A:** The organization and people who design, deploy, and operate it.

**Q2046.** Name an accountability practice.
**A:** Governance, clear ownership, review boards, audit logs, and human oversight.

**Q2047.** A company says "the algorithm decided" and takes no responsibility. Which principle is violated?
**A:** Accountability.

**Q2048.** What is an audit trail?
**A:** A record of decisions and actions that lets you review what an AI system did.

**Q2049.** Matching: "People can understand how results are produced." Which principle?
**A:** Transparency.

**Q2050.** Matching: "Treat similar people equally." Which principle?
**A:** Fairness.

**Q2051.** Matching: "Work well and safely even when unexpected things happen." Which principle?
**A:** Reliability and safety.

**Q2052.** Matching: "Protect personal data." Which principle?
**A:** Privacy and security.

**Q2053.** Matching: "Design for people of all abilities." Which principle?
**A:** Inclusiveness.

**Q2054.** Matching: "Humans own the outcomes." Which principle?
**A:** Accountability.

---

## 1.8 How Generative AI Models Work

**Q2055.** What is generative AI?
**A:** AI that creates new content such as text, images, code, or audio from a prompt.

**Q2056.** What is a large language model (LLM)?
**A:** A model trained on huge amounts of text that predicts and generates language.

**Q2057.** What is a small language model (SLM)?
**A:** A smaller, cheaper, faster language model suited to narrower tasks or limited hardware.

**Q2058.** What architecture do most modern language models use?
**A:** The transformer.

**Q2059.** What is a token?
**A:** A small chunk of text, such as a word or part of a word, that a model reads and writes.

**Q2060.** Is a token always one word?
**A:** No. Words can be split into several tokens, and short words may be one token.

**Q2061.** What is tokenization?
**A:** Splitting text into tokens that a model can process.

**Q2062.** What is an embedding?
**A:** A list of numbers that represents the meaning of text (or an image) so similar items are close together.

**Q2063.** What are embeddings used for?
**A:** Semantic search, recommendations, clustering, and retrieval for grounded answers.

**Q2064.** What is the attention mechanism?
**A:** A way for the model to weigh which parts of the input matter most for each output token.

**Q2065.** How does an LLM generate text?
**A:** It predicts the next token repeatedly, one at a time, based on the prompt and what it has produced so far.

**Q2066.** What is pretraining?
**A:** Training a model on a very large general dataset to learn language patterns.

**Q2067.** What is fine-tuning?
**A:** Further training a pretrained model on your own data to adapt its style or behavior for a task.

**Q2068.** What is a foundation model?
**A:** A large pretrained model that can be adapted to many tasks.

**Q2069.** What is a multimodal model?
**A:** A model that can work with more than one kind of input or output, such as text, images, and audio.

**Q2070.** What is a prompt?
**A:** The input text and instructions you give a model.

**Q2071.** What is a completion or response?
**A:** The output the model generates for a prompt.

**Q2072.** What is the context window?
**A:** The maximum amount of tokens a model can consider at once, including prompt and response.

**Q2073.** What happens if your prompt exceeds the context window?
**A:** It must be shortened, or the model cannot process all of it.

**Q2074.** What is inference?
**A:** Using a trained model to produce outputs for new inputs.

**Q2075.** What is training?
**A:** Teaching a model by adjusting its parameters from data.

**Q2076.** What are model parameters (weights)?
**A:** The learned numbers inside a model that determine its behavior.

**Q2077.** What is retrieval-augmented generation (RAG)?
**A:** Fetching relevant documents and adding them to the prompt so the model answers from your data.

**Q2078.** What problem does RAG help reduce?
**A:** Hallucinations and out-of-date answers.

**Q2079.** What is grounding?
**A:** Tying a model's answers to trusted sources of data.

**Q2080.** RAG or fine-tuning: best for answers based on frequently changing company documents?
**A:** RAG.

**Q2081.** RAG or fine-tuning: best for teaching a consistent style or format?
**A:** Fine-tuning.

**Q2082.** What is a vector database or vector index?
**A:** A store that finds items by similarity of their embeddings.

**Q2083.** What does a diffusion model do?
**A:** Generates images by gradually turning noise into a picture guided by a prompt.

**Q2084.** Which kind of model generates images from text?
**A:** An image generation model, often a diffusion model.

**Q2085.** Does a language model "know" facts like a database?
**A:** No. It predicts likely text, so it can be wrong and should be verified.

**Q2086.** What is the knowledge cutoff of a model?
**A:** The date after which it has no training data.

---

## 1.9 Choosing an AI Model

**Q2087.** What should drive the choice of a model?
**A:** The task, quality needed, cost, speed, supported inputs, and compliance needs.

**Q2088.** Which model type for chat and writing text?
**A:** A language (chat) model.

**Q2089.** Which model type for describing a photo?
**A:** A multimodal model that accepts images.

**Q2090.** Which model type to turn text into vectors for search?
**A:** An embedding model.

**Q2091.** Which model type for turning a prompt into a picture?
**A:** An image generation model.

**Q2092.** Which model type for transcribing audio?
**A:** A speech-to-text model.

**Q2093.** Which model type for reading spoken prompts and answering?
**A:** A multimodal model that accepts audio, or speech-to-text plus a language model.

**Q2094.** What is a reasoning model?
**A:** A model designed to work through multi-step problems, often slower but better at complex tasks.

**Q2095.** Bigger model or smaller model: lower cost and latency?
**A:** Smaller.

**Q2096.** Bigger model or smaller model: usually better on complex, open-ended tasks?
**A:** Bigger.

**Q2097.** What is a model catalog?
**A:** A browsable list of available models with details, such as those in Microsoft Foundry.

**Q2098.** What is a benchmark?
**A:** A standard test used to compare model quality on tasks.

**Q2099.** Why compare models on your own data?
**A:** Public benchmarks may not reflect your task, so test with your own examples.

**Q2100.** What are open-weight models?
**A:** Models whose trained weights are published so they can be run and adapted by others.

**Q2101.** What is latency?
**A:** The time between sending a request and receiving the response.

**Q2102.** What is throughput?
**A:** How many requests or tokens a system can handle per unit of time.

---

## 1.10 Deployment Options and Configuration Parameters

**Q2103.** What does it mean to deploy a model?
**A:** Making it available at an endpoint so apps can call it.

**Q2104.** What is an endpoint?
**A:** A URL that apps use to send requests to a deployed model.

**Q2105.** How do apps usually authenticate to a deployed model?
**A:** With an API key or, better, Microsoft Entra ID.

**Q2106.** What is pay-as-you-go (standard) deployment?
**A:** You are billed for the tokens you use, with no reserved capacity.

**Q2107.** What is provisioned throughput?
**A:** Reserved model capacity at a fixed price for predictable performance.

**Q2108.** Which deployment suits unpredictable, light usage?
**A:** Pay-as-you-go.

**Q2109.** Which deployment suits steady high-volume production with latency needs?
**A:** Provisioned throughput.

**Q2110.** How are language model calls typically priced?
**A:** Per token, for input and output.

**Q2111.** What is a quota or rate limit?
**A:** A cap on how many tokens or requests you can send in a period.

**Q2112.** What is the temperature parameter?
**A:** A setting that controls randomness: low is more focused and repeatable, high is more varied and creative.

**Q2113.** Which temperature for factual, consistent answers?
**A:** Low.

**Q2114.** Which temperature for brainstorming creative ideas?
**A:** Higher.

**Q2115.** What does top_p (nucleus sampling) do?
**A:** Limits choices to the most likely tokens whose probabilities add up to p.

**Q2116.** What does max tokens (max output tokens) control?
**A:** The maximum length of the response.

**Q2117.** What are frequency and presence penalties?
**A:** Settings that discourage the model from repeating tokens or topics.

**Q2118.** What is a stop sequence?
**A:** Text that tells the model to stop generating when it appears.

**Q2119.** What is the system message (system prompt)?
**A:** Instructions that set the model's role, tone, and rules for the conversation.

**Q2120.** Should you change both temperature and top_p at once?
**A:** Usually adjust one, not both, to keep behavior predictable.

**Q2121.** What is a seed parameter for?
**A:** Making outputs more repeatable across calls where supported.

**Q2122.** What does a low max tokens value risk?
**A:** Responses getting cut off mid-answer.

**Q2123.** What is streaming?
**A:** Receiving the response in pieces as it is generated, so users see text sooner.

**Q2124.** What is content filtering in a deployment?
**A:** Built-in checks that screen prompts and responses for harmful content categories.

**Q2125.** Why monitor a deployed model?
**A:** To track cost, quality, latency, and misuse.
