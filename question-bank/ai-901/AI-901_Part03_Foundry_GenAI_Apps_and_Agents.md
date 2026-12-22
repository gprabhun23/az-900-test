# AI-901 Part 03 — Microsoft Foundry: Generative AI Apps and Agents (Skill Group 2: Implement AI Solutions by Using Microsoft Foundry, 55–60%)

**Covers:** prompts · deploying and chatting with a model in the Foundry portal · building a chat client with the Foundry SDK · creating and testing a single agent · building an agent client

---

## 3.1 Microsoft Foundry Basics

**Q2256.** What is Microsoft Foundry?
**A:** Microsoft's platform for building, testing, and managing AI apps and agents, with models, tools, and a portal.

**Q2257.** What is the Foundry portal?
**A:** The web interface where you browse models, deploy them, try them in playgrounds, and build agents.

**Q2258.** What is a Foundry project?
**A:** A workspace that holds your deployments, agents, data connections, and settings for one solution.

**Q2259.** What is a Foundry resource?
**A:** The Azure resource that hosts your projects and gives access to models and tools.

**Q2260.** Where do you find models to use in Foundry?
**A:** In the model catalog.

**Q2261.** What can you do in a playground?
**A:** Try a deployed model or agent interactively and adjust settings without writing code.

**Q2262.** Which tools in Foundry handle speech, language, vision, and extraction?
**A:** Foundry Tools (formerly Azure AI services), such as Azure Speech, Azure Language, and Content Understanding.

**Q2263.** Is Foundry only for Microsoft's own models?
**A:** No. The catalog also includes models from partners and the open-source community.

**Q2264.** What do you need before you can use Foundry?
**A:** An Azure subscription and permissions to create or use a Foundry resource and project.

**Q2265.** What is the main way to give an app secure access to a project without keys in code?
**A:** Microsoft Entra ID authentication with appropriate roles.

**Q2266.** What does the project endpoint do?
**A:** It is the address your code uses to connect to your Foundry project.

**Q2267.** Why use RBAC with Foundry?
**A:** To control who can deploy models, edit agents, or only use them.

---

## 3.2 Writing Effective Prompts

**Q2268.** What is a system prompt?
**A:** Instructions that set the model's role, tone, rules, and limits for all turns.

**Q2269.** What is a user prompt?
**A:** The message or question from the user in a turn.

**Q2270.** What is an assistant message?
**A:** A previous reply from the model, kept in the conversation history.

**Q2271.** What are the three common message roles?
**A:** System, user, and assistant.

**Q2272.** Why does a chat app resend earlier messages with each request?
**A:** The model has no memory, so history must be included to keep context.

**Q2273.** Name qualities of an effective prompt.
**A:** Clear task, relevant context, desired format, constraints, and examples where helpful.

**Q2274.** What is prompt engineering?
**A:** Crafting and refining prompts to get better, more reliable results.

**Q2275.** Why specify the output format?
**A:** So results are consistent and easy for an app to use, such as a bulleted list or JSON.

**Q2276.** What is a persona in a system prompt?
**A:** A defined role, such as "You are a helpful travel assistant".

**Q2277.** Why tell a model what to do when it does not know?
**A:** To reduce guessing, such as "If unsure, say you don't know".

**Q2278.** What is few-shot prompting?
**A:** Including a few example inputs and outputs so the model copies the pattern.

**Q2279.** What is chain-of-thought prompting?
**A:** Asking the model to reason step by step before answering, which can help on multi-step problems.

**Q2280.** What is prompt chaining?
**A:** Splitting a task into steps, using one model call's output as input to the next.

**Q2281.** What is a grounding prompt?
**A:** Providing source text and telling the model to answer only from it.

**Q2282.** Why put important instructions clearly and early?
**A:** Models follow clear, specific instructions better than vague ones.

**Q2283.** What is a prompt template?
**A:** A reusable prompt with placeholders filled in at run time.

**Q2284.** How can you reduce prompt injection risk?
**A:** Separate instructions from user content, filter inputs and outputs, limit tool permissions, and test attacks.

**Q2285.** Vague or specific: "Write something about our product" or "Write a 50-word upbeat product blurb for new parents"?
**A:** The specific one.

**Q2286.** A model answers too long. What prompt change helps?
**A:** State a length limit, such as "Answer in three sentences".

**Q2287.** A model answers in the wrong tone. What helps?
**A:** Set the tone in the system prompt and give an example.

**Q2288.** Where should rules that always apply, such as "never give legal advice", go?
**A:** In the system prompt.

---

## 3.3 Deploying and Chatting with a Model in the Portal

**Q2289.** What are the basic steps to use a model in Foundry?
**A:** Pick a model in the catalog, deploy it, then test it in the chat playground.

**Q2290.** What do you choose when you deploy a model?
**A:** The model, a deployment name, the deployment type, and capacity or quota.

**Q2291.** What is a deployment name used for?
**A:** Your code refers to the deployment by this name when calling the model.

**Q2292.** Is the deployment name always the same as the model name?
**A:** No, you can choose it.

**Q2293.** What can you adjust in the chat playground?
**A:** The system message, temperature, max tokens, and other parameters.

**Q2294.** Why test in the playground before coding?
**A:** To check model fit and prompt quality quickly and cheaply.

**Q2295.** What does "view code" in a playground give you?
**A:** Sample code that reproduces the call so you can use it in an app.

**Q2296.** Where can you see token usage?
**A:** In the response details and in monitoring and cost tools.

**Q2297.** What can you add to a playground chat to answer from your own files?
**A:** Your data as a grounding source, so the model uses it to answer.

**Q2298.** What do you do if a deployment fails because of quota?
**A:** Reduce requested capacity, choose another region or type, or request more quota.

**Q2299.** Can you delete a deployment you no longer need?
**A:** Yes, which stops further use of it.

**Q2300.** How do you compare two models fairly?
**A:** Run the same prompts on both and compare quality, cost, and latency.

**Q2301.** Which parameter makes answers more repeatable in the playground?
**A:** Lower temperature.

**Q2302.** What is a multimodal deployment in the playground?
**A:** A model you can send images (or audio) along with text.

---

## 3.4 Building a Chat Client with the Foundry SDK

**Q2303.** What is the Foundry SDK?
**A:** A code library that lets your app connect to a Foundry project and call models and agents.

**Q2304.** Which languages have Foundry SDKs?
**A:** Several, including Python, C#, JavaScript/TypeScript, and Java.

**Q2305.** What are the main steps in a lightweight chat client?
**A:** Authenticate, connect to the project, get a chat client for your deployment, send messages, and read the reply.

**Q2306.** What does the client need to know to call a model?
**A:** The project endpoint, credentials, and the deployment name.

**Q2307.** What is the recommended way to authenticate in code?
**A:** Microsoft Entra ID (for example with DefaultAzureCredential), instead of hard-coded keys.

**Q2308.** Why avoid hard-coding keys?
**A:** Keys can leak through code repositories and logs.

**Q2309.** Where can you keep configuration such as the endpoint?
**A:** In environment variables or app settings.

**Q2310.** How does a chat loop keep context?
**A:** It appends each user and assistant message to a list and sends the full list each time.

**Q2311.** What does the system message look like in code?
**A:** The first item in the messages list with the role "system".

**Q2312.** What can you read from a chat response?
**A:** The generated message text and usage information such as token counts.

**Q2313.** How do you stream a response in code?
**A:** Request streaming and handle each chunk as it arrives.

**Q2314.** What happens when your messages list grows very long?
**A:** You can exceed the context window, so trim or summarize older turns.

**Q2315.** What should an app do when a call fails with a rate limit error?
**A:** Wait and retry with backoff, or reduce request rate.

**Q2316.** What should an app do when content is blocked by a filter?
**A:** Handle the error and show a safe message instead of failing silently.

**Q2317.** How do you pass settings like temperature in code?
**A:** As parameters on the chat request.

**Q2318.** How can a chat client return structured data?
**A:** Ask for a response format such as JSON and validate it before use.

**Q2319.** Is the SDK needed to call a model?
**A:** No, you can also call REST endpoints directly, but the SDK is simpler.

---

## 3.5 Creating and Testing a Single Agent

**Q2320.** What is a Foundry agent?
**A:** A configured AI assistant made of a model, instructions, and tools that can act on user requests.

**Q2321.** What are the main parts of an agent?
**A:** A model, instructions, tools, and optionally knowledge sources.

**Q2322.** What are agent instructions?
**A:** The system-level guidance that defines the agent's role, rules, and how to use its tools.

**Q2323.** Name common agent tools.
**A:** File search over your documents, code interpreter, web search, and your own functions or APIs.

**Q2324.** What does a file search tool do?
**A:** Lets the agent find and use content from uploaded documents to answer.

**Q2325.** What does a code interpreter tool do?
**A:** Lets the agent write and run code, for example to analyze data or make charts.

**Q2326.** What is a function tool?
**A:** A tool that lets the agent ask your app to run your own code and return results.

**Q2327.** What is a knowledge source for an agent?
**A:** Data the agent can retrieve to ground its answers, such as files or search indexes.

**Q2328.** What is a conversation thread?
**A:** A record of messages between a user and an agent that keeps context across turns.

**Q2329.** What is a run?
**A:** One execution of an agent on a thread, where it reasons and may call tools to produce a reply.

**Q2330.** What steps create a single-agent solution in the portal?
**A:** Create an agent, choose a model, write instructions, add tools or knowledge, and test in the agent playground.

**Q2331.** Why test an agent in the playground?
**A:** To check instructions, tool use, and answers before building an app around it.

**Q2332.** How do you improve an agent that picks the wrong tool?
**A:** Make the instructions and tool descriptions clearer.

**Q2333.** How do you stop an agent from answering outside its scope?
**A:** State scope limits in the instructions and test out-of-scope questions.

**Q2334.** What should you review when testing an agent?
**A:** Answer quality, tool calls made, grounding, safety, and edge cases.

**Q2335.** Single-agent or multi-agent: one agent handles all steps with its tools?
**A:** Single-agent.

**Q2336.** What is tracing for agents?
**A:** Recording each step, tool call, and model call to understand and debug behavior.

**Q2337.** Why give agents the least tools and permissions needed?
**A:** To limit the harm of mistakes or misuse.

**Q2338.** What is human approval for tool calls?
**A:** Requiring a person to confirm sensitive actions before the agent proceeds.

**Q2339.** An agent must answer HR questions from policy PDFs. Which tool?
**A:** File search (knowledge from the PDFs).

**Q2340.** An agent must calculate statistics from a spreadsheet. Which tool?
**A:** Code interpreter.

**Q2341.** An agent must create a support ticket in your system. Which tool?
**A:** A function (or API) tool.

**Q2342.** An agent needs current information from the internet. Which tool?
**A:** A web search tool.

---

## 3.6 Building a Client Application for an Agent

**Q2343.** What does a client app for an agent do?
**A:** Connects to the project, finds the agent, creates a thread, sends user messages, and shows replies.

**Q2344.** What identifies the agent your app should use?
**A:** The agent's name or ID in the project.

**Q2345.** What are the typical steps in an agent client?
**A:** Authenticate, connect to the project, get the agent, create a thread, add a message, run the agent, and read the response.

**Q2346.** Why create a thread per user conversation?
**A:** To keep each person's context separate.

**Q2347.** What if the agent calls one of your functions?
**A:** Your client runs the function and returns the result so the agent can continue.

**Q2348.** How can the client show progress for long runs?
**A:** Stream events or poll the run status.

**Q2349.** What should a client display if a run fails?
**A:** A helpful error and a way to retry.

**Q2350.** Where should a client store thread IDs?
**A:** With the user's session or account, so they can continue later.

**Q2351.** What risk exists if clients share one thread among users?
**A:** Users could see each other's data and context.

**Q2352.** Should the client trust everything the agent returns?
**A:** No. Validate outputs, especially before acting on them.

**Q2353.** How do you limit what the client sends to the agent?
**A:** Send only the data needed for the task.

**Q2354.** What is a lightweight client?
**A:** A small app, such as a console or simple web app, that demonstrates calling the agent.

**Q2355.** How do you secure a deployed agent app?
**A:** Use Entra ID, least-privilege roles, input and output filtering, and logging.

**Q2356.** Which is used to call a model directly: the chat client or the agent client?
**A:** The chat client; the agent client calls a configured agent.

**Q2357.** When should you pick an agent over a plain chat client?
**A:** When the solution needs tools, knowledge, or multi-step actions.
