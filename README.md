# YouTube Video Summarizer and Q&A Bot

An AI-powered application that extracts transcripts from YouTube videos, generates concise summaries, and answers questions about video content using IBM WatsonX and advanced natural language processing.

## Features

- **Automatic Transcript Extraction**: Retrieves English transcripts from YouTube videos (both manual and auto-generated)
- **Intelligent Summarization**: Generates concise summaries of video content using IBM Granite LLM
- **Question Answering**: Answers specific questions about video content using RAG (Retrieval-Augmented Generation)
- **User-Friendly Interface**: Interactive Gradio web interface for easy interaction
- **Vector Search**: Efficient similarity search using FAISS for accurate context retrieval

## Architecture

The application follows a RAG-based architecture:

1. **Transcript Extraction**: Uses YouTube Transcript API to fetch video transcripts
2. **Text Processing**: Processes and chunks transcripts for optimal embedding
3. **Embedding**: Converts text chunks to vectors using IBM SLATE-30M model
4. **Vector Storage**: Stores embeddings in FAISS index for efficient retrieval
5. **Question Answering**: Retrieves relevant context and generates answers using IBM Granite-3-2-8B model

## Prerequisites

- Python 3.8 or higher
- IBM WatsonX account with access to:
  - IBM Granite-3-2-8B-Instruct model
  - IBM SLATE-30M-English-RTRVR-v2 embedding model
- Internet connection for YouTube API access

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd youtube-summarizer-qa
```

2. Install required dependencies:
```bash
pip install gradio
pip install youtube-transcript-api
pip install langchain
pip install langchain-ibm
pip install langchain-community
pip install ibm-watsonx-ai
pip install faiss-cpu
```

Or install from requirements file:
```bash
pip install -r requirements.txt
```

## Configuration

### IBM WatsonX Setup

1. Sign up for IBM WatsonX at [https://www.ibm.com/watsonx](https://www.ibm.com/watsonx)
2. Obtain your API credentials
3. Update the credentials in the code:
   - URL: `https://us-south.ml.cloud.ibm.com`
   - Project ID: Replace `"skills-network"` with your project ID

## Usage

### Starting the Application

Run the application:
```bash
python app.py
```

The interface will launch at `http://localhost:7860`

### Using the Interface

1. **Enter YouTube URL**: Paste a YouTube video URL in the input field
2. **Generate Summary**: Click "Summarize Video" to get a concise summary
3. **Ask Questions**: Enter a question about the video and click "Ask a Question"

### Example

```
Video URL: https://www.youtube.com/watch?v=dQw4w9WgXcQ

Summary: [AI-generated summary of the video content]

Question: "What is the main topic discussed in this video?"
Answer: [Context-aware answer based on video transcript]
```



### Core Functions

- `get_video_id(url)`: Extracts YouTube video ID from URL
- `get_transcript(url)`: Fetches English transcript from YouTube
- `process(transcript)`: Formats transcript with timestamps
- `chunk_transcript()`: Splits transcript into manageable chunks
- `setup_credentials()`: Configures IBM WatsonX credentials
- `initialize_watsonx_llm()`: Initializes the language model
- `setup_embedding_model()`: Sets up the embedding model
- `create_faiss_index()`: Creates vector index for similarity search
- `summarize_video()`: Generates video summary
- `answer_question()`: Answers questions using RAG

### Models Used

- **LLM**: IBM Granite-3-2-8B-Instruct (for summarization and Q&A)
- **Embeddings**: IBM SLATE-30M-English-RTRVR-v2 (for vector embeddings)

## Technical Details

### Text Chunking

- Chunk size: 200 characters
- Chunk overlap: 20 characters
- Method: Recursive Character Text Splitter

### Model Parameters

- Decoding method: Greedy
- Max new tokens: 900

### Retrieval Settings

- Top-k retrieval: 7 similar chunks
- Vector store: FAISS

## Limitations

- Only supports English transcripts
- Requires videos to have available transcripts (manual or auto-generated)
- API rate limits apply based on IBM WatsonX usage tier
- Summary quality depends on transcript accuracy

## Troubleshooting

### No Transcript Available
- Ensure the video has English captions/subtitles enabled
- Check if the video is publicly accessible

### API Errors
- Verify IBM WatsonX credentials are correct
- Check project ID and API endpoint
- Ensure you have sufficient API quota

### Installation Issues
- Use Python 3.8 or higher
- Consider using a virtual environment
- Install dependencies one by one if batch installation fails

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- YouTube Transcript API for transcript extraction
- IBM WatsonX for AI models
- LangChain for RAG implementation
- FAISS for efficient vector search
- Gradio for the user interface

## Contact

For questions or support, please open an issue in the repository.

## Roadmap

- [ ] Support for multiple languages
- [ ] Export summaries to PDF/DOCX
- [ ] Batch processing of multiple videos
- [ ] Custom model fine-tuning options
- [ ] Timestamp-based answer citations
- [ ] Integration with other video platforms

---

**Note**: This project requires an active IBM WatsonX account and proper API credentials to function.
