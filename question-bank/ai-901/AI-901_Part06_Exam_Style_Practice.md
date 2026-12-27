# AI-901 Exam-style Practice (original questions)

**Q5001.** A chat app gets "rate limit exceeded" errors at peak time, but response quality is fine. What should you change?
- A. Lower the temperature
- B. Add more few-shot examples
- C. Turn on content filters
- D. Increase the tokens-per-minute quota of the model deployment
**A:** D. Increase the tokens-per-minute quota of the model deployment. TPM controls throughput. The other settings do not raise the request capacity.

**Q5002.** You need the model to give more predictable, less varied answers. Which setting do you lower?
- A. Maximum output tokens
- B. Number of deployments
- C. Temperature
- D. Tokens-per-minute quota
**A:** C. Temperature. Lower temperature reduces randomness.

**Q5003.** Replies from a deployed model are being cut off mid-sentence. What should you raise?
- A. Content filter severity
- B. Maximum output tokens
- C. Temperature
- D. Frequency penalty
**A:** B. Maximum output tokens. The output token limit caps response length.

**Q5004.** Where do you put instructions that define an assistant's role and tone for every conversation?
- A. System message
- B. User prompt
- C. Content filter
- D. Model catalog
**A:** A. System message. The system message applies across the whole conversation.

**Q5005.** You want a model to copy a specific output format by showing it two sample pairs. Which technique is this?
- A. Fine-tuning
- B. Retrieval-augmented generation
- C. Zero-shot prompting
- D. Few-shot prompting
**A:** D. Few-shot prompting. Examples inside the prompt are few-shot; no training happens.

**Q5006.** A chatbot must answer from current company policy documents without retraining the model. What should you use?
- A. A higher temperature
- B. A larger output token limit
- C. Retrieval-augmented generation
- D. Fine-tuning on old policies
**A:** C. Retrieval-augmented generation. RAG retrieves current content and adds it to the prompt.

**Q5007.** Which responsible AI principle is met by telling users they are chatting with an AI and explaining its limits?
- A. Fairness
- B. Transparency
- C. Inclusiveness
- D. Privacy and security
**A:** B. Transparency. Transparency means people understand what the system is and what it cannot do.

**Q5008.** An app adds captions and screen-reader support so people with disabilities can use it. Which principle is this?
- A. Inclusiveness
- B. Accountability
- C. Reliability and safety
- D. Transparency
**A:** A. Inclusiveness. Inclusiveness is about designing for everyone.

**Q5009.** A loan model approves similar applicants at different rates based on gender. Which principle is at risk?
- A. Transparency
- B. Inclusiveness
- C. Privacy and security
- D. Fairness
**A:** D. Fairness. Similar people should be treated similarly.

**Q5010.** Customer data used by an AI app must be encrypted and access restricted. Which principle does this support?
- A. Accountability
- B. Inclusiveness
- C. Privacy and security
- D. Fairness
**A:** C. Privacy and security. It protects personal data from exposure.

**Q5011.** A company names an owner who must approve each model release and answer for its effects. Which principle is this?
- A. Inclusiveness
- B. Accountability
- C. Reliability and safety
- D. Fairness
**A:** B. Accountability. People remain responsible for the system.

**Q5012.** A medical triage model is stress-tested with noisy and incomplete inputs before release. Which principle is this?
- A. Reliability and safety
- B. Transparency
- C. Fairness
- D. Inclusiveness
**A:** A. Reliability and safety. It checks the system behaves safely in unusual conditions.

**Q5013.** A retailer wants to know whether product reviews are positive or negative. Which capability fits?
- A. Key phrase extraction
- B. Named entity recognition
- C. Language detection
- D. Sentiment analysis
**A:** D. Sentiment analysis. Sentiment analysis scores opinion.

**Q5014.** You need to pull person names, places and dates out of news articles. Which capability fits?
- A. Summarization
- B. Translation
- C. Named entity recognition
- D. Sentiment analysis
**A:** C. Named entity recognition. NER finds and labels entities.

**Q5015.** You need the main talking points of each support ticket as short terms. Which capability fits?
- A. Object detection
- B. Key phrase extraction
- C. Language detection
- D. Speech synthesis
**A:** B. Key phrase extraction. Key phrases are the main topics.

**Q5016.** A kiosk must read its answers aloud. Which capability do you need?
- A. Text to speech
- B. Speech to text
- C. Speaker recognition
- D. Optical character recognition
**A:** A. Text to speech. Text to speech synthesizes audio.

**Q5017.** Call recordings stored as files must be turned into text overnight. Which option fits best?
- A. Real-time transcription from a microphone
- B. Speech synthesis
- C. Image analysis
- D. Batch transcription
**A:** D. Batch transcription. Batch transcription processes stored audio asynchronously.

**Q5018.** You must locate every car in a photo and draw a box around each. Which vision task is this?
- A. Optical character recognition
- B. Image generation
- C. Object detection
- D. Image classification
**A:** C. Object detection. Detection returns positions; classification only labels the whole image.

**Q5019.** You need to read the text printed on a photographed street sign. Which capability fits?
- A. Sentiment analysis
- B. Optical character recognition
- C. Object detection
- D. Image generation
**A:** B. Optical character recognition. OCR extracts text from images.

**Q5020.** A designer wants new pictures created from a written description. What should you deploy?
- A. An image generation model
- B. An embedding model
- C. A speech model
- D. A text classification model
**A:** A. An image generation model. Image generation models create pictures from prompts.

**Q5021.** You want invoice number, vendor and total returned as structured fields from many layouts. What should you use?
- A. Azure AI Search only
- B. Azure Speech
- C. A temperature setting
- D. Azure Content Understanding
**A:** D. Azure Content Understanding. Content Understanding extracts fields defined in an analyzer.

**Q5022.** In Content Understanding, what defines which fields to extract from your content?
- A. A content filter
- B. A model deployment's TPM
- C. An analyzer with a field schema
- D. A system message
**A:** C. An analyzer with a field schema. The analyzer and its schema describe the output.

**Q5023.** Which component turns text into vectors so that similar meanings can be found?
- A. A content filter
- B. An embedding model
- C. A speech model
- D. An image generation model
**A:** B. An embedding model. Embeddings represent meaning as numbers.

**Q5024.** What separates an AI agent from a basic chat completion app?
- A. It can use tools and take steps to reach a goal
- B. It never needs a model
- C. It only returns fixed scripted replies
- D. It runs without any instructions
**A:** A. It can use tools and take steps to reach a goal. Agents combine a model, instructions and tools.

**Q5025.** Which three things typically make up an agent in Microsoft Foundry?
- A. A dataset, a firewall and a queue
- B. A GPU, a kernel and a compiler
- C. A dashboard, an alert and a budget
- D. A model, instructions and tools
**A:** D. A model, instructions and tools. The model reasons, instructions guide, tools act.

**Q5026.** Harmful user prompts must be blocked before the model answers. What should you configure?
- A. A larger context window
- B. More output tokens
- C. Content filters or guardrails
- D. A higher TPM quota
**A:** C. Content filters or guardrails. Guardrails screen inputs and outputs.

**Q5027.** A model confidently states a product feature that does not exist. What is this called?
- A. Grounding
- B. A hallucination (fabrication)
- C. Overfitting
- D. Tokenization
**A:** B. A hallucination (fabrication). Grounding with source data reduces it.

**Q5028.** Which term describes the amount of text a model can consider in one request?
- A. Context window
- B. Temperature
- C. Deployment type
- D. Confidence score
**A:** A. Context window. It covers both input and output tokens.

**Q5029.** Yes or No: Increasing a deployment's tokens-per-minute quota retrains the model.
- A. Yes
- B. No
**A:** B. No. It only changes throughput.

**Q5030.** Yes or No: A lower temperature makes a model's responses more focused.
- A. Yes
- B. No
**A:** A. Yes. Randomness is reduced.

**Q5031.** Yes or No: Retrieval-augmented generation changes the model's weights.
- A. Yes
- B. No
**A:** B. No. It adds retrieved content to the prompt.

**Q5032.** Yes or No: A system message can restrict which topics an assistant discusses.
- A. Yes
- B. No
**A:** A. Yes. It guides behaviour, though guardrails are still needed.

**Q5033.** Yes or No: Removing a gender column guarantees that a model is unbiased.
- A. Yes
- B. No
**A:** B. No. Other features can act as proxies.

**Q5034.** Yes or No: Human review of high-impact AI decisions supports accountability.
- A. Yes
- B. No
**A:** A. Yes. People stay responsible.

**Q5035.** Yes or No: Publishing a model's intended use and limitations supports transparency.
- A. Yes
- B. No
**A:** A. Yes. Users learn what to expect.

**Q5036.** Yes or No: Sentiment analysis translates text into another language.
- A. Yes
- B. No
**A:** B. No. It scores opinion; translation is separate.

**Q5037.** Yes or No: Speech to text can produce a transcript from recorded audio.
- A. Yes
- B. No
**A:** A. Yes. That is transcription.

**Q5038.** Yes or No: Image classification returns the position of every object in an image.
- A. Yes
- B. No
**A:** B. No. That is object detection.

**Q5039.** Yes or No: Optical character recognition can read text from a scanned receipt.
- A. Yes
- B. No
**A:** A. Yes. OCR extracts printed text.

**Q5040.** Yes or No: Content Understanding can work with audio and video as well as documents and images.
- A. Yes
- B. No
**A:** A. Yes. It is multimodal.

**Q5041.** Yes or No: A model must be deployed before an application can call it.
- A. Yes
- B. No
**A:** A. Yes. The app calls a deployment.

**Q5042.** Yes or No: An agent can call an external API as a tool.
- A. Yes
- B. No
**A:** A. Yes. Tools let agents act.

**Q5043.** Yes or No: Content filters remove the need to test an AI application.
- A. Yes
- B. No
**A:** B. No. Testing and monitoring are still needed.
