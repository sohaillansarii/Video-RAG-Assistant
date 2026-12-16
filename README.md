# Video RAG Assistant

Video RAG Assistant is a meeting and video intelligence tool that turns any video into something you can read, search, and talk to. Provide a YouTube link or a local file, and the app transcribes the audio, generates a session title, writes a structured summary, extracts key points, and lets you ask questions about the content through a chat interface powered by retrieval-augmented generation (RAG).

Answers in the chat are grounded in the video's own transcript, so you can skip scrubbing through a long recording and simply ask for the part you need.

## Features

- **Flexible input:** accepts a YouTube URL or a local audio/video file path
- **Local transcription:** speech-to-text with OpenAI Whisper running on your own machine
- **Language selection:** choose the processing language from the sidebar, with translation support
- **Title generation:** creates a concise session title automatically
- **Summarisation:** produces a structured summary with headings and bullet points
- **Extraction:** pulls out the key points from the discussion
- **Chat with your meeting:** ask follow-up questions and get answers retrieved from the transcript
- **Full transcript view:** read the complete transcript in a collapsible panel


## Demo

The screenshots below show the app processing a video about common myths (breakfast, carrots, camel humps, and more).


### YOUTUBE Video :

[![YouTube Video](https://img.youtube.com/vi/_oBS3lpvCFg/0.jpg)](https://youtu.be/_oBS3lpvCFg?si=gpg-RzBBlkXInhO9)



### Analysis Output: Title, Summary, and Transcript

After you click **Analyse**, the app generates a session title, a sectioned summary, and a full transcript. Here it titled the video "Breakfast Myths, Camel Humps, and Nutrition" and organised the summary into topics such as Nutrition & Eating Habits.

![Summary and transcript view](image1.png)

### Chat with Your Meeting

Once the video is processed, you can ask questions in plain language. In this example, asking "any myths about carrots?" returns the night-vision story, and a follow-up about animals returns the owl and spider myths covered in the video.

![Chat with your meeting](image2.png)

## How It Works

1. **Input:** a YouTube URL or file path is provided and a language is selected.
2. **Audio processing:** audio is downloaded with yt-dlp and prepared with pydub and FFmpeg.
3. **Transcription:** Whisper converts the speech to text locally.
4. **Analysis:** an LLM, orchestrated with LangChain, generates the title, summary, and key points from the transcript.
5. **Indexing:** the transcript is split into chunks, embedded with HuggingFace sentence-transformers, and stored in ChromaDB.
6. **Question answering:** for each question, the most relevant chunks are retrieved and passed to the LLM, which answers from that context.


## Development Note

The entire project, including the transcription pipeline, summarisation and extraction logic, vector indexing, and the retrieval-based chat, was designed and built by me. The only exception is the frontend in `app.py`, which was created with the help of AI. This let me concentrate on the core backend and RAG logic while still delivering a clean, modern interface.

## Author

**Sohail Ansari**
