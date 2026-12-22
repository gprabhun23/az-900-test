# AI-901 Part 02 — AI Workloads: Text, Speech, Vision, and Information Extraction (Skill Group 1, continued)

**Covers:** common AI workloads including generative and agentic AI · text analysis · speech · computer vision and image generation · extracting information from text, images, audio, and video · machine learning basics

---

## 2.1 Common AI Workloads

**Q2126.** What is an AI workload?
**A:** A type of problem AI is used to solve, such as language, speech, vision, or prediction.

**Q2127.** Name the common AI workloads in this exam.
**A:** Generative AI, agentic AI, text analysis, speech, computer vision, and information extraction.

**Q2128.** Which workload creates new text, images, or code?
**A:** Generative AI.

**Q2129.** Which workload understands meaning in text, such as sentiment?
**A:** Text analysis (natural language processing).

**Q2130.** Which workload converts speech to text and text to speech?
**A:** Speech.

**Q2131.** Which workload interprets images and video?
**A:** Computer vision.

**Q2132.** Which workload pulls structured fields from documents, forms, audio, or video?
**A:** Information extraction.

**Q2133.** Which workload uses AI that plans and takes actions with tools to reach a goal?
**A:** Agentic AI.

**Q2134.** What is a copilot?
**A:** A generative AI assistant that helps a person with tasks.

**Q2135.** What is natural language processing (NLP)?
**A:** AI that works with human language in text or speech.

**Q2136.** What is anomaly detection?
**A:** Finding unusual data points, such as fraud or equipment faults.

**Q2137.** What is forecasting?
**A:** Predicting future values, such as sales, from past data.

**Q2138.** A shop wants to flag odd card transactions. Which workload?
**A:** Anomaly detection.

**Q2139.** A company wants to predict next month's demand. Which workload?
**A:** Forecasting (machine learning prediction).

**Q2140.** An app should answer customer questions in natural language. Which workload?
**A:** Generative AI (a conversational assistant).

---

## 2.2 Generative AI and Agentic AI Scenarios

**Q2141.** Name common generative AI uses.
**A:** Chat assistants, summarizing, drafting content, code generation, translation, and image creation.

**Q2142.** What is a prompt engineering technique that adds examples to the prompt?
**A:** Few-shot prompting.

**Q2143.** What is zero-shot prompting?
**A:** Asking the model to do a task with no examples.

**Q2144.** What is an AI agent?
**A:** A system that uses a model to reason, plan, and use tools to complete tasks, often with some autonomy.

**Q2145.** How does an agent differ from a simple chatbot?
**A:** An agent can decide steps and call tools or services to act, not just reply with text.

**Q2146.** What are tools for an agent?
**A:** Capabilities the agent can call, such as search, code execution, or business APIs.

**Q2147.** What is function calling?
**A:** A model returning a structured request for your app to run a function, with arguments.

**Q2148.** What is a multi-agent system?
**A:** Several agents with different roles working together on a task.

**Q2149.** What is agent memory?
**A:** Stored context from earlier steps or conversations that the agent can reuse.

**Q2150.** An assistant must look up an order and issue a refund through company systems. Which AI type?
**A:** An agent that uses tools.

**Q2151.** A user wants a summary of a long report. Which AI type?
**A:** Generative AI.

**Q2152.** Why must agents have limits and oversight?
**A:** Because they can take real actions, mistakes or misuse can have real consequences.

**Q2153.** What is a copilot versus an autonomous agent?
**A:** A copilot assists while the person stays in control; an agent can carry out steps on its own.

---

## 2.3 Text Analysis

**Q2154.** Name common text analysis techniques.
**A:** Keyword (key phrase) extraction, entity detection, sentiment analysis, and summarization.

**Q2155.** What is key phrase extraction?
**A:** Finding the main talking points in text.

**Q2156.** What is entity detection (named entity recognition)?
**A:** Finding items such as people, places, organizations, dates, and quantities in text.

**Q2157.** What is entity linking?
**A:** Matching a mention in text to a known entry, such as a Wikipedia page.

**Q2158.** What is sentiment analysis?
**A:** Judging whether text is positive, negative, neutral, or mixed.

**Q2159.** What is opinion mining?
**A:** Finding sentiment about specific aspects, such as the battery in a product review.

**Q2160.** What is text summarization?
**A:** Condensing long text into a short version that keeps the key points.

**Q2161.** Extractive or abstractive: picks key sentences from the original?
**A:** Extractive.

**Q2162.** Extractive or abstractive: writes new sentences that capture the meaning?
**A:** Abstractive.

**Q2163.** What is language detection?
**A:** Identifying which language a piece of text is written in.

**Q2164.** What is PII detection?
**A:** Finding and optionally masking personal data in text.

**Q2165.** What is text classification?
**A:** Assigning text to one or more categories, such as topics.

**Q2166.** What is machine translation?
**A:** Automatically converting text from one language to another.

**Q2167.** What is question answering?
**A:** Returning answers to user questions from a knowledge source.

**Q2168.** What is conversational language understanding?
**A:** Working out a user's intent and the details in what they say, such as "book a flight to Paris".

**Q2169.** What is an intent?
**A:** The goal behind what a user says.

**Q2170.** What is an entity in a conversation?
**A:** A detail in the user's request, such as a city or date.

**Q2171.** Reviews say "great screen but terrible battery". Which technique gives separate opinions on screen and battery?
**A:** Opinion mining (aspect-based sentiment).

**Q2172.** A team needs the names of companies mentioned in news. Which technique?
**A:** Entity detection.

**Q2173.** A team needs the three most important phrases of each article. Which technique?
**A:** Key phrase extraction.

**Q2174.** A team needs a two-line digest of each email. Which technique?
**A:** Summarization.

**Q2175.** A support team wants to hide credit card numbers in transcripts. Which feature?
**A:** PII detection and redaction.

**Q2176.** Which Azure service family covers text analysis features?
**A:** Azure Language (in Foundry Tools).

---

## 2.4 Speech

**Q2177.** What is speech recognition?
**A:** Converting spoken audio into text (speech-to-text).

**Q2178.** What is speech synthesis?
**A:** Converting text into spoken audio (text-to-speech).

**Q2179.** Name common uses of speech-to-text.
**A:** Captions, call transcription, voice commands, and dictation.

**Q2180.** Name common uses of text-to-speech.
**A:** Voice assistants, audiobooks, accessibility readers, and phone menus.

**Q2181.** What is speech translation?
**A:** Translating spoken words into another language, as text or speech.

**Q2182.** What is a neural voice?
**A:** A natural-sounding synthetic voice created with deep learning.

**Q2183.** What is SSML?
**A:** Speech Synthesis Markup Language, used to control pronunciation, pitch, speed, and pauses.

**Q2184.** What is a custom voice?
**A:** A synthetic voice trained to match a specific brand voice, with consent.

**Q2185.** What is real-time transcription?
**A:** Converting speech to text as it is spoken.

**Q2186.** What is batch transcription?
**A:** Transcribing stored audio files in bulk.

**Q2187.** What is speaker diarization?
**A:** Working out who spoke when in an audio recording.

**Q2188.** What is a wake word?
**A:** A phrase that activates a voice assistant, such as a device name.

**Q2189.** What factors make speech recognition harder?
**A:** Background noise, accents, domain jargon, and poor microphones.

**Q2190.** How can recognition of specialist terms improve?
**A:** Use custom vocabulary or a customized speech model.

**Q2191.** A hospital wants live captions in a meeting. Which capability?
**A:** Speech-to-text (real-time transcription).

**Q2192.** A bank wants its phone system to read balances aloud. Which capability?
**A:** Text-to-speech.

**Q2193.** A conference wants spoken talks translated live for other languages. Which capability?
**A:** Speech translation.

**Q2194.** Which Azure service family covers speech features?
**A:** Azure Speech (in Foundry Tools).

**Q2195.** What privacy consideration applies to voice data?
**A:** Voice can identify people, so get consent and protect recordings.

---

## 2.5 Computer Vision and Image Generation

**Q2196.** What is computer vision?
**A:** AI that interprets images and video.

**Q2197.** What is image classification?
**A:** Assigning a label to a whole image, such as "cat".

**Q2198.** What is object detection?
**A:** Finding objects in an image and drawing boxes around each one.

**Q2199.** What is semantic segmentation?
**A:** Labeling each pixel by what it belongs to, such as road or sky.

**Q2200.** What is optical character recognition (OCR)?
**A:** Reading printed or handwritten text from images.

**Q2201.** What is image captioning?
**A:** Describing an image in a sentence.

**Q2202.** What is image tagging?
**A:** Listing words that describe what appears in an image.

**Q2203.** What is face detection?
**A:** Finding where faces are in an image.

**Q2204.** Why are face recognition features restricted?
**A:** They carry high privacy and fairness risks, so access and use are limited.

**Q2205.** What is video analysis?
**A:** Finding events, objects, speech, and scenes across video.

**Q2206.** What is a multimodal model's vision ability?
**A:** Accepting images in prompts and answering questions about them.

**Q2207.** Classification or object detection: "this picture contains a dog"?
**A:** Image classification.

**Q2208.** Classification or object detection: "a dog is at these coordinates"?
**A:** Object detection.

**Q2209.** A retailer wants to count products on a shelf photo. Which technique?
**A:** Object detection.

**Q2210.** A user uploads a receipt photo and wants the text. Which technique?
**A:** OCR.

**Q2211.** A website wants alt text for images automatically. Which technique?
**A:** Image captioning.

**Q2212.** A quality team wants to classify items as defective or fine. Which technique?
**A:** Image classification.

**Q2213.** What is image generation?
**A:** Creating new images from text prompts or other images.

**Q2214.** What is image editing with AI?
**A:** Changing parts of an image using a prompt, such as removing or replacing an object.

**Q2215.** What risks come with image generation?
**A:** Deepfakes, copyright issues, biased depictions, and harmful content.

**Q2216.** What is a watermark or content credential on generated images?
**A:** A marker that shows the image was AI-generated.

**Q2217.** What controls reduce harmful image output?
**A:** Content filters on prompts and results.

**Q2218.** What makes a good image prompt?
**A:** Clear subject, style, setting, and details such as lighting and composition.

**Q2219.** What is a negative prompt?
**A:** Text describing what you do not want in the image, where supported.

---

## 2.6 Extracting Information from Text, Images, Audio, and Video

**Q2220.** What is information extraction?
**A:** Turning unstructured content into structured fields you can use in apps and databases.

**Q2221.** Name content types that can be sources.
**A:** Documents, forms, images, audio, and video.

**Q2222.** What is document intelligence?
**A:** Extracting text, tables, and key-value fields from documents and forms.

**Q2223.** What is a key-value pair in a form?
**A:** A label and its value, such as "Invoice number: 1042".

**Q2224.** What is a table extraction?
**A:** Reading rows and columns from a table in a document.

**Q2225.** What is layout analysis?
**A:** Finding text, tables, headings, and structure on a page.

**Q2226.** What is a prebuilt model for extraction?
**A:** A ready-made extractor for common documents such as invoices or receipts.

**Q2227.** What is a custom extraction schema?
**A:** A definition of the fields you want pulled from your own content type.

**Q2228.** What is a confidence score?
**A:** A number showing how sure the system is about an extracted value.

**Q2229.** Why use confidence scores?
**A:** To send low-confidence results to a person for review.

**Q2230.** What can be extracted from audio?
**A:** Transcripts, speakers, topics, summaries, and key details.

**Q2231.** What can be extracted from video?
**A:** Scenes, spoken words, on-screen text, objects, and summaries.

**Q2232.** A company has thousands of scanned invoices. Which workload?
**A:** Information extraction (document processing).

**Q2233.** A call center wants summaries and key details from recorded calls. Which workload?
**A:** Information extraction from audio.

**Q2234.** A media team wants chapters and key moments from videos. Which workload?
**A:** Information extraction from video.

**Q2235.** Which Azure service handles extraction across documents, images, audio, and video?
**A:** Azure Content Understanding (in Foundry Tools).

**Q2236.** OCR or information extraction: reads text only?
**A:** OCR.

**Q2237.** OCR or information extraction: returns named fields like total and vendor?
**A:** Information extraction.

---

## 2.7 Machine Learning Basics (Supporting Concepts)

**Q2238.** What is machine learning?
**A:** Training models to find patterns in data and make predictions without being explicitly programmed.

**Q2239.** What is supervised learning?
**A:** Learning from labeled examples where the right answer is known.

**Q2240.** What is unsupervised learning?
**A:** Finding structure in unlabeled data.

**Q2241.** What are features and labels?
**A:** Features are the inputs; the label is the answer to predict.

**Q2242.** What is classification?
**A:** Predicting a category, such as spam or not spam.

**Q2243.** What is regression?
**A:** Predicting a number, such as a price.

**Q2244.** What is clustering?
**A:** Grouping similar items without predefined labels.

**Q2245.** Classification, regression, or clustering: predict house price?
**A:** Regression.

**Q2246.** Classification, regression, or clustering: tag email as spam?
**A:** Classification.

**Q2247.** Classification, regression, or clustering: group customers by behavior?
**A:** Clustering.

**Q2248.** What is a training set versus a test set?
**A:** Training data teaches the model; test data checks how well it works on new data.

**Q2249.** What is overfitting?
**A:** A model that fits training data too closely and performs poorly on new data.

**Q2250.** What is deep learning?
**A:** Machine learning using many-layered neural networks.

**Q2251.** What is a neural network?
**A:** A model made of connected layers of simple units that learn patterns.

**Q2252.** What is accuracy?
**A:** The share of predictions that are correct.

**Q2253.** What are precision and recall?
**A:** Precision is how many predicted positives are right; recall is how many real positives were found.

**Q2254.** Which Azure service builds and trains custom machine learning models?
**A:** Azure Machine Learning.

**Q2255.** Does generative AI replace the need for traditional machine learning?
**A:** No. Predictive tasks such as forecasting often still suit traditional models.
