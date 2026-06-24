# ⚡ Groq Chatbot

A minimal, fast chatbot application powered by [Groq](https://groq.com/) and built with [Streamlit](https://streamlit.io/). This application provides a simple chat interface to interact with the Llama 3.3 70B model through the Groq API.

## Features

- **Fast Responses**: Powered by Groq's ultra-fast LLM inference
- **Streamlit UI**: Clean, intuitive web interface
- **Chat History**: Maintains conversation history within a session
- **Token Management**: Automatic message trimming to stay within token limits
- **Easy Setup**: Simple environment variable configuration

## Requirements

- Python 3.8+
- Groq API key (get one at [Groq Console](https://console.groq.com))

## Installation

1. **Clone the repository** (or download the files)
   ```bash
   cd groq-chatbot
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file in the project root:
   ```
   GROQ_API_KEY=your_groq_api_key_here
   ```

## Usage

Run the Streamlit app:

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501/`

## Project Structure

- **app.py**: Main Streamlit application with the chat interface
- **utils.py**: Utility functions for token counting, message trimming, and API formatting
- **requirements.txt**: Python package dependencies
- **.env**: Environment variables (not tracked in git)

## How It Works

1. User sends a message through the Streamlit chat interface
2. The message is added to the chat history
3. Groq API processes the conversation with the Llama 3.3 70B model
4. Response is streamed back and displayed in real-time
5. Conversation history is maintained in Streamlit's session state

## Utility Functions

- `count_tokens()`: Estimates token count using rough approximation (~1.3 tokens per word)
- `trim_history()`: Keeps conversation history within a token budget (default: 6000 tokens)
- `format_messages_for_api()`: Formats messages for Groq API with system prompt
- `stream_response()`: Streams responses from the API to the UI

## Configuration

The chatbot uses the **llama-3.3-70b-versatile** model by default. To change the model, edit `app.py` line 40.

Supported models on Groq can be found in the [Groq documentation](https://console.groq.com/docs/models).

## Troubleshooting

**"Invalid API Key" error**: Make sure your `GROQ_API_KEY` is set correctly in the `.env` file.

**"ModuleNotFoundError"**: Ensure all dependencies are installed with `pip install -r requirements.txt`.

**Streamlit not found**: Install Streamlit with `pip install streamlit`.

## License

MIT License - feel free to use and modify this project.

## Support

For issues with the Groq API, refer to the [Groq Documentation](https://console.groq.com/docs).
For Streamlit help, visit [Streamlit Docs](https://docs.streamlit.io/).
