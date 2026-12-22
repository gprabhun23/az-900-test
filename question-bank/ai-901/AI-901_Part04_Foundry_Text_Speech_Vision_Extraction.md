# AI-901 Part 04 — Microsoft Foundry: Text, Speech, Vision, Image Generation, and Information Extraction (Skill Group 2, continued)

**Covers:** text analysis apps · spoken prompts with multimodal models · Azure Speech apps · interpreting images · generating images · vision apps · Content Understanding for documents, images, audio, and video

---

## 4.1 Text Analysis Applications

**Q2358.** Which Foundry Tool provides text analysis features?
**A:** Azure Language.

**Q2359.** Name text analysis features an app can call.
**A:** Sentiment analysis, key phrase extraction, entity recognition, language detection, PII detection, and summarization.

**Q2360.** What do you need to call a text analysis feature?
**A:** The resource endpoint and credentials, plus the text to analyze.

**Q2361.** What does a sentiment result usually contain?
**A:** An overall label (positive, negative, neutral, or mixed) and confidence scores.

**Q2362.** What does an entity result contain?
**A:** The entity text, its category, and a confidence score.

**Q2363.** Why check confidence scores in your app?
**A:** To decide when to trust a result or ask a person to review.

**Q2364.** How can a language model do text analysis instead of a dedicated feature?
**A:** Prompt it to classify, extract, or summarize, and ask for a structured format.

**Q2365.** Dedicated text analysis feature or LLM prompt: predictable, consistent output at low cost per call?
**A:** The dedicated feature.

**Q2366.** Dedicated text analysis feature or LLM prompt: flexible tasks that need custom reasoning?
**A:** An LLM prompt.

**Q2367.** What is a lightweight text analysis app?
**A:** A small program that sends text to the service and prints or uses the results.

**Q2368.** How should an app send many documents efficiently?
**A:** Send them in batches within the service limits.

**Q2369.** What should an app do before analyzing text containing personal data?
**A:** Consider masking PII and follow privacy rules.

**Q2370.** What are text length limits for?
**A:** Each request has maximum sizes, so long text must be split.

**Q2371.** What is language detection's output?
**A:** The detected language, with a confidence score.

---

## 4.2 Spoken Prompts with a Multimodal Model

**Q2372.** What does it mean to respond to spoken prompts?
**A:** The app takes audio from a user and returns an answer from a model.

**Q2373.** What is one approach to answer spoken prompts?
**A:** Convert speech to text, send the text to a language model, then optionally convert the reply to speech.

**Q2374.** What is another approach?
**A:** Send the audio directly to a deployed multimodal model that accepts audio.

**Q2375.** What is a benefit of a multimodal model that takes audio?
**A:** It can use tone and context directly, with fewer separate steps.

**Q2376.** What do you need to deploy for audio prompts?
**A:** A model that supports audio input.

**Q2377.** How is audio sent to the model in an app?
**A:** As encoded audio data in the request, in a supported format.

**Q2378.** What does the app do with the model's text reply?
**A:** Shows it, or turns it into speech with text-to-speech.

**Q2379.** Why keep a system prompt in a voice assistant?
**A:** To set tone, length, and rules for spoken answers, usually short and clear.

**Q2380.** Why should voice answers be short?
**A:** Long text is tiring to listen to.

**Q2381.** What is latency's impact in voice apps?
**A:** Delays feel unnatural, so use streaming and fast models.

**Q2382.** What privacy steps apply to recorded voice?
**A:** Get consent, limit retention, and secure the audio.

**Q2383.** What if the model cannot understand the audio clearly?
**A:** Ask the user to repeat or rephrase.

---

## 4.3 Applications with Azure Speech

**Q2384.** Which Foundry Tool provides speech features?
**A:** Azure Speech.

**Q2385.** What does the Speech SDK let you do?
**A:** Add speech recognition, synthesis, and translation to apps.

**Q2386.** What is a speech configuration?
**A:** Settings for the speech client, such as endpoint, credentials, language, and voice.

**Q2387.** How do you choose the spoken language to recognize?
**A:** Set the recognition language in the speech configuration.

**Q2388.** How do you choose a voice for synthesis?
**A:** Set the voice name in the speech configuration.

**Q2389.** What audio sources can recognition use?
**A:** A microphone or an audio file or stream.

**Q2390.** Where can synthesized audio go?
**A:** To the speaker, a file, or a stream.

**Q2391.** What is continuous recognition?
**A:** Recognizing speech over a long period, such as a meeting, rather than one phrase.

**Q2392.** What is single-shot recognition?
**A:** Recognizing one utterance, such as a command.

**Q2393.** What does a recognition result contain?
**A:** The text, a reason code, and details such as timing.

**Q2394.** What reason indicates speech was not recognized?
**A:** A "no match" reason, which the app should handle.

**Q2395.** What does speech translation return?
**A:** The recognized text and translations into target languages.

**Q2396.** How do you control pronunciation and pauses?
**A:** Use SSML.

**Q2397.** What can you do to improve recognition of product names?
**A:** Add custom phrases or use a customized model.

**Q2398.** What is a viseme?
**A:** Mouth-shape data that lets an animated avatar match synthesized speech.

**Q2399.** Which feature turns a meeting recording into a transcript with speaker labels?
**A:** Transcription with diarization.

**Q2400.** A kiosk must read instructions aloud in several languages. Which feature?
**A:** Text-to-speech with the right voice per language.

**Q2401.** An app must obey spoken commands such as "next page". Which feature?
**A:** Speech recognition (speech-to-text).

---

## 4.4 Interpreting Visual Input with a Multimodal Model

**Q2402.** How can a multimodal model use an image?
**A:** You include the image in the prompt, and the model can describe or answer questions about it.

**Q2403.** How do you send an image to a model in code?
**A:** As an image URL or encoded image data in the message content.

**Q2404.** What can you ask a multimodal model about an image?
**A:** To describe it, read text, count items, spot issues, or compare images.

**Q2405.** What do you need to deploy to use images in prompts?
**A:** A model that supports image input.

**Q2406.** Can you send text and images in the same message?
**A:** Yes.

**Q2407.** Why give a clear question with an image?
**A:** The model works best with a specific task, such as "List the damaged items".

**Q2408.** What are limits of image understanding?
**A:** It can misread small text, miscount, or make wrong guesses, so verify important results.

**Q2409.** Which is better for exact object coordinates: multimodal prompt or dedicated detection model?
**A:** A dedicated detection model.

**Q2410.** Which is better for flexible questions about a picture: multimodal prompt or dedicated model?
**A:** A multimodal prompt.

**Q2411.** What privacy concern applies to images?
**A:** Images can contain faces, license plates, or private documents, so handle them carefully.

**Q2412.** Can a model identify real people from a photo?
**A:** Models are generally restricted from doing so, and identity use is a risk area.

**Q2413.** What can be sent for an accessibility description of a photo?
**A:** The image with a prompt such as "Write alt text for this image".

---

## 4.5 Generating Visual Outputs

**Q2414.** What is needed to create images with AI in Foundry?
**A:** Deploy an image generation model, then send it a text prompt.

**Q2415.** What do image generation requests usually include?
**A:** The prompt and options such as image size, quality, and number of images.

**Q2416.** What does the response contain?
**A:** The generated image data or a link to it.

**Q2417.** How do you get a better image?
**A:** Make the prompt specific about subject, style, color, and composition, then refine.

**Q2418.** Are results the same every time for one prompt?
**A:** No. Results vary unless controlled.

**Q2419.** What safety checks apply to image generation?
**A:** Content filters on prompts and outputs.

**Q2420.** What should apps tell users about generated images?
**A:** That they are AI-generated.

**Q2421.** What is image editing or inpainting?
**A:** Changing part of an existing image using a prompt and often a mask.

**Q2422.** What rights concern applies to generated images?
**A:** Copyright and likeness, so avoid copying protected works or real people's images without permission.

**Q2423.** Which is used to create a new picture from a description: vision analysis or image generation?
**A:** Image generation.

---

## 4.6 Applications with Vision Capabilities

**Q2424.** Which Foundry Tool provides image analysis features such as captions, tags, and OCR?
**A:** Azure Vision.

**Q2425.** What does Azure Vision image analysis return?
**A:** Captions, tags, detected objects, text read from the image, and more.

**Q2426.** What is a "visual features" setting?
**A:** The list of analysis types you ask the service to run on an image.

**Q2427.** How do you send an image to a vision service?
**A:** By URL or as image data in the request.

**Q2428.** What does a detected object result include?
**A:** A label, a confidence score, and a bounding box.

**Q2429.** What is a bounding box?
**A:** A rectangle giving the position and size of a detected object.

**Q2430.** What does the read (OCR) result include?
**A:** The lines and words of text and their positions.

**Q2431.** What is a custom vision model?
**A:** A model you train on your own labeled images to recognize your specific items.

**Q2432.** When would you train a custom model?
**A:** When general models do not recognize your specific products or defects well.

**Q2433.** What is a lightweight vision app?
**A:** A small program that sends an image and shows the analysis.

**Q2434.** What image limits should an app respect?
**A:** Supported formats and maximum file size and dimensions.

**Q2435.** How do you reduce false alarms in a vision app?
**A:** Set a confidence threshold and test with real images.

**Q2436.** What is a smart crop or thumbnail feature?
**A:** Cropping to keep the most important region of an image.

---

## 4.7 Extracting Information with Azure Content Understanding

**Q2437.** What is Azure Content Understanding?
**A:** A Foundry Tool that uses AI to turn documents, images, audio, and video into structured data.

**Q2438.** What is an analyzer in Content Understanding?
**A:** A configuration that defines what to extract and how from a type of content.

**Q2439.** What does a field schema define?
**A:** The fields you want back, with names, types, and descriptions.

**Q2440.** Can you use prebuilt analyzers?
**A:** Yes, for common content such as invoices, receipts, and other typical formats.

**Q2441.** Can you create your own analyzer?
**A:** Yes, with a custom schema for your own content.

**Q2442.** What can be extracted from documents and forms?
**A:** Text, tables, layout, and fields such as vendor, date, and total.

**Q2443.** What can be extracted from images?
**A:** Descriptions, text, and defined fields such as what a chart or photo shows.



**Q2444.** What does a result include besides the value?
**A:** Often a confidence score and where in the content the value came from.

**Q2445.** How does an app use extracted fields?
**A:** It saves them to a database or triggers workflows such as invoice approval.

**Q2446.** What is the typical flow of an extraction app?
**A:** Choose or build an analyzer, send content for analysis, wait for the result, then read the fields.

**Q2447.** Why might analysis be asynchronous?
**A:** Large files such as long videos take time, so you submit and then fetch the result.

**Q2448.** What do you do with low-confidence fields?
**A:** Route them for human review.

**Q2449.** Why is a clear field description important in a custom schema?
**A:** It guides the AI on what to extract.

**Q2450.** What is a benefit of one service across content types?
**A:** One approach for documents, images, audio, and video, so teams learn and manage one tool.

**Q2451.** OCR or Content Understanding: returns structured fields from a purchase order?
**A:** Content Understanding.

**Q2452.** Speech-to-text or Content Understanding: needs summary and topic fields from call recordings?
**A:** Content Understanding.

**Q2453.** A lightweight extraction app needs what from the Foundry project or resource?
**A:** The endpoint and credentials to call the analyzer.

---

## 4.8 Exam-Style Scenarios for Foundry

**Q2454.** A team wants a chatbot with a fixed polite personality. Where do they set that?
**A:** In the system prompt.

**Q2455.** A team wants to try three models quickly with no code. Which tool?
**A:** The Foundry portal playground.

**Q2456.** A developer wants a small console app that chats with a deployed model. Which tool?
**A:** The Foundry SDK chat client.

**Q2457.** A bot must answer from 200 internal PDFs. Which agent tool or approach?
**A:** File search (RAG) over the PDFs.

**Q2458.** A solution must read invoices and return vendor and total. Which service?
**A:** Content Understanding.

**Q2459.** A call center wants live captions of agent calls. Which service?
**A:** Azure Speech (speech-to-text).

**Q2460.** A retailer wants to identify products in shelf photos with boxes. Which approach?
**A:** Object detection (a vision service or custom model).

**Q2461.** A website wants a custom hero image from a text description. Which model type?
**A:** An image generation model.

**Q2462.** A company wants to know if reviews are positive or negative. Which feature?
**A:** Sentiment analysis in Azure Language.

**Q2463.** A voice app must reply aloud in a natural voice. Which feature?
**A:** Text-to-speech with a neural voice.

**Q2464.** A user uploads a damaged-item photo and asks "what is wrong?" Which approach?
**A:** A multimodal model with the image in the prompt.

**Q2465.** A solution must keep conversation context across turns. What does the app do?
**A:** Keep and resend the message history (or use an agent thread).

**Q2466.** A model keeps inventing facts about company policy. Which fix is best?
**A:** Ground it with company data through RAG and tell it to answer only from the sources.

**Q2467.** A deployed app must avoid keys in source control. What should it use?
**A:** Microsoft Entra ID authentication.

**Q2468.** A team wants consistent, factual answers. Which parameter change?
**A:** Lower the temperature.

**Q2469.** An agent should not delete records without approval. Which control?
**A:** Human approval for sensitive tool calls.

**Q2470.** A model's replies are cut off mid-sentence. Which setting?
**A:** Increase max tokens.

**Q2471.** Which principle applies when telling users "this answer was generated by AI"?
**A:** Transparency.
