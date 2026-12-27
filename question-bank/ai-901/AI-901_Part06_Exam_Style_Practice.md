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

**Q5044.** A team wants to test several chat models with the same prompt before choosing one. Where should they do this?
- A. The model playground in Microsoft Foundry
- B. The Azure cost analysis page
- C. The resource group's access control page
- D. The activity log
**A:** A. The model playground in Microsoft Foundry. The playground lets you try prompts against deployed models.

**Q5045.** You need to compare models by quality, cost and throughput before deploying. What should you use?
- A. Content filter settings
- B. Speech Studio only
- C. Azure Policy
- D. Model benchmarks in the model catalog
**A:** D. Model benchmarks in the model catalog. Benchmarks support side-by-side comparison.

**Q5046.** Which value does your application code need in order to send requests to a deployed model?
- A. The training dataset
- B. The resource group tags
- C. The endpoint, a credential and the deployment name
- D. Only the Azure subscription name
**A:** C. The endpoint, a credential and the deployment name. The call targets a deployment at an endpoint and must authenticate.

**Q5047.** You want an app to authenticate to Foundry without storing keys. What should you use?
- A. Anonymous access
- B. Microsoft Entra ID authentication
- C. A key written into the source code
- D. A shared password in a text file
**A:** B. Microsoft Entra ID authentication. Entra ID avoids secrets in code.

**Q5048.** A support bot must remember what the user said earlier in the same chat. What should the app do?
- A. Send the conversation history with each request
- B. Raise the temperature
- C. Increase the TPM quota
- D. Retrain the model after each message
**A:** A. Send the conversation history with each request. The model does not remember on its own.

**Q5049.** What is a token in a language model?
- A. An Azure access role
- B. A billing account
- C. A trained image
- D. A small unit of text such as a word or part of a word
**A:** D. A small unit of text such as a word or part of a word. Text is split into tokens for processing and billing.

**Q5050.** Which setting limits how likely unusual words are by sampling only from the most probable tokens?
- A. TPM quota
- B. Context window
- C. Top p
- D. Maximum output tokens
**A:** C. Top p. Top p is nucleus sampling.

**Q5051.** You ask a model to classify text without giving any examples. Which technique is this?
- A. Grounding
- B. Zero-shot prompting
- C. Few-shot prompting
- D. Fine-tuning
**A:** B. Zero-shot prompting. No examples are provided.

**Q5052.** You need a model to adopt a specialised style consistently, and prompting is not enough. What can you do?
- A. Fine-tune the model with example data
- B. Raise the output token limit
- C. Change the deployment name
- D. Turn off content filters
**A:** A. Fine-tune the model with example data. Fine-tuning changes behaviour using training examples.

**Q5053.** Which capability lets a single model accept both an image and a text question?
- A. Tokenization
- B. Batch processing
- C. Autoscaling
- D. Multimodal input
**A:** D. Multimodal input. Multimodal models handle more than one data type.

**Q5054.** A user uploads a photo and asks "What is damaged here?". What should you deploy?
- A. A text to speech voice
- B. A language detector
- C. A multimodal model that accepts images
- D. An embedding model only
**A:** C. A multimodal model that accepts images. The model must understand the image and the question.

**Q5055.** You need to turn a spoken meeting into text as people speak. Which option fits?
- A. Key phrase extraction
- B. Real-time speech to text
- C. Batch transcription of a stored file
- D. Text to speech
**A:** B. Real-time speech to text. Real-time recognition returns text during speech.

**Q5056.** Which markup lets you control pitch, rate and pauses in synthesized speech?
- A. Speech Synthesis Markup Language (SSML)
- B. JSON schema
- C. YAML pipeline
- D. SQL
**A:** A. Speech Synthesis Markup Language (SSML). SSML adjusts how speech sounds.

**Q5057.** A travel app must speak a German translation of what an English speaker says. Which capability fits?
- A. Sentiment analysis
- B. Object detection
- C. Entity recognition
- D. Speech translation
**A:** D. Speech translation. It translates spoken input.

**Q5058.** You must shorten long reports into a few sentences. Which capability fits?
- A. Speech recognition
- B. Image classification
- C. Summarization
- D. Language detection
**A:** C. Summarization. Summarization condenses content.

**Q5059.** A form of free text may arrive in any language and must be routed by language. What do you use first?
- A. Speaker recognition
- B. Language detection
- C. Key phrase extraction
- D. Image generation
**A:** B. Language detection. Detect the language before routing.

**Q5060.** You must hide credit card numbers and addresses in chat logs. Which capability fits?
- A. PII detection and redaction
- B. Sentiment analysis
- C. Text to speech
- D. Image tagging
**A:** A. PII detection and redaction. It finds and masks personal information.

**Q5061.** A factory wants to label each photo of a part as "good" or "defective". Which task is this?
- A. Speech translation
- B. Summarization
- C. Entity recognition
- D. Image classification
**A:** D. Image classification. One label per image.

**Q5062.** In information extraction, what does a confidence score tell you?
- A. How long the file is
- B. Which region processed it
- C. How sure the system is about an extracted value
- D. How much the request cost
**A:** C. How sure the system is about an extracted value. Low scores can be sent for human review.

**Q5063.** An extracted invoice total has low confidence. What is the best design?
- A. Raise the temperature
- B. Send it to a person to review
- C. Accept it automatically
- D. Delete the invoice
**A:** B. Send it to a person to review. Human review handles uncertain results.

**Q5064.** You need searchable answers over thousands of company PDFs using meaning, not only exact words. What should you use?
- A. Vector search in Azure AI Search
- B. A higher TPM quota
- C. Speech synthesis
- D. Image generation
**A:** A. Vector search in Azure AI Search. Vector search matches by similarity of embeddings.

**Q5065.** Which describes grounding?
- A. Training a model from scratch
- B. Compressing the model
- C. Encrypting the prompt
- D. Supplying trusted source data so answers are based on it
**A:** D. Supplying trusted source data so answers are based on it. Grounding reduces invented answers.

**Q5066.** Which attack tries to make a model ignore its instructions through crafted input?
- A. Data drift
- B. Tokenization
- C. Prompt injection
- D. Overfitting
**A:** C. Prompt injection. Use guardrails and least-privilege tools.

**Q5067.** An agent needs to run calculations on an uploaded spreadsheet. Which tool helps?
- A. Language detection
- B. Code interpreter
- C. Text to speech
- D. A content filter
**A:** B. Code interpreter. It runs code to analyse data.

**Q5068.** An agent must answer from a set of uploaded documents. Which tool should you add?
- A. File search
- B. Image generation
- C. Speech translation
- D. A higher temperature
**A:** A. File search. File search retrieves passages from documents.

**Q5069.** An agent can issue refunds. What is the safest design for large amounts?
- A. Let the agent decide without logging
- B. Remove the instructions
- C. Use a higher temperature
- D. Require human approval before the action
**A:** D. Require human approval before the action. High-impact actions need oversight.

**Q5070.** Which workload fits "predict next month's sales from past sales"?
- A. Speech synthesis
- B. Entity recognition
- C. Machine learning regression or forecasting
- D. Object detection
**A:** C. Machine learning regression or forecasting. It predicts a number from historical data.

**Q5071.** Which describes generative AI?
- A. A network firewall
- B. AI that creates new content from patterns it learned
- C. AI that only stores files
- D. A database query language
**A:** B. AI that creates new content from patterns it learned. Output is newly generated.

**Q5072.** A voice assistant must be tested with many accents before release. Which principle does this mainly support?
- A. Inclusiveness
- B. Accountability
- C. Transparency
- D. Privacy and security
**A:** A. Inclusiveness. It should work for people with varied speech.

**Q5073.** A system logs why an AI recommendation was made so users can understand it. Which principle is this?
- A. Inclusiveness
- B. Privacy and security
- C. Fairness
- D. Transparency
**A:** D. Transparency. Explanations make decisions understandable.

**Q5074.** Training data contains personal records that are not needed for the task. What should you do?
- A. Publish the data
- B. Disable access control
- C. Remove or minimise the unnecessary personal data
- D. Keep everything in case it is useful
**A:** C. Remove or minimise the unnecessary personal data. Data minimisation protects privacy.

**Q5075.** A model's accuracy drops months after release because customer behaviour changed. What should you do?
- A. Hide the results
- B. Monitor it and update the model or data
- C. Ignore it
- D. Remove the logs
**A:** B. Monitor it and update the model or data. Ongoing monitoring supports reliability.

**Q5076.** Yes or No: A model deployment name is used by the application when calling the model.
- A. Yes
- B. No
**A:** A. Yes. The request targets the deployment.

**Q5077.** Yes or No: Temperature controls how many requests per minute are allowed.
- A. Yes
- B. No
**A:** B. No. TPM and request limits control throughput.

**Q5078.** Yes or No: Sending chat history uses more input tokens.
- A. Yes
- B. No
**A:** A. Yes. History is part of the input.

**Q5079.** Yes or No: Fine-tuning is always required to use your own company data.
- A. Yes
- B. No
**A:** B. No. RAG can ground answers without training.

**Q5080.** Yes or No: Embeddings can be used to find documents with similar meaning.
- A. Yes
- B. No
**A:** A. Yes. Close vectors mean similar content.

**Q5081.** Yes or No: A generative model can produce answers that are wrong but sound confident.
- A. Yes
- B. No
**A:** A. Yes. This is why verification matters.

**Q5082.** Yes or No: Grounding guarantees that every answer is correct.
- A. Yes
- B. No
**A:** B. No. It reduces errors but does not remove them.

**Q5083.** Yes or No: Speech to text and text to speech are the same operation.
- A. Yes
- B. No
**A:** B. No. They convert in opposite directions.

**Q5084.** Yes or No: Speech translation can output translated speech.
- A. Yes
- B. No
**A:** A. Yes. It can return text or synthesized audio.

**Q5085.** Yes or No: Key phrase extraction identifies whether text is positive or negative.
- A. Yes
- B. No
**A:** B. No. That is sentiment analysis.

**Q5086.** Yes or No: Named entity recognition can identify organisations in text.
- A. Yes
- B. No
**A:** A. Yes. Organisations are an entity category.

**Q5087.** Yes or No: Object detection can return bounding boxes.
- A. Yes
- B. No
**A:** A. Yes. Boxes show where objects are.

**Q5088.** Yes or No: An image generation model reads printed text from invoices as its main purpose.
- A. Yes
- B. No
**A:** B. No. That is OCR or information extraction.

**Q5089.** Yes or No: Content Understanding lets you define custom fields to extract.
- A. Yes
- B. No
**A:** A. Yes. You define them in an analyzer schema.

**Q5090.** Yes or No: An agent can use more than one tool.
- A. Yes
- B. No
**A:** A. Yes. It chooses the tool it needs.

**Q5091.** Yes or No: Agents never need instructions if they have tools.
- A. Yes
- B. No
**A:** B. No. Instructions define goals and limits.

**Q5092.** Yes or No: Content filters can check both prompts and responses.
- A. Yes
- B. No
**A:** A. Yes. Both directions can be screened.

**Q5093.** Yes or No: Responsible AI only matters after a system is released.
- A. Yes
- B. No
**A:** B. No. It applies from design onwards.

**Q5094.** Yes or No: Telling users that content was AI-generated supports transparency.
- A. Yes
- B. No
**A:** A. Yes. People know its origin.

**Q5095.** Yes or No: An AI system can be held accountable instead of the people who deploy it.
- A. Yes
- B. No
**A:** B. No. People and organisations remain accountable.
