# Q&A Chatbot

A Streamlit chatbot that uses Groq for responses and Google Serper for web search.

## Setup

1. Create API keys for [Groq](https://console.groq.com/keys) and [Serper](https://serper.dev/).
2. In the project root, create a file named `.env` and add your keys:

   ```dotenv
   GROQ_API_KEY=your_groq_api_key
   SERPER_API_KEY=your_serper_api_key
   ```

   Replace the placeholder values with your keys. Keep `.env` private; it is excluded from Git.
3. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the chatbot from the project root:

   ```bash
   streamlit run app.py
   ```

## Conversation history

The app keeps the displayed conversation in Streamlit session state and uses a LangGraph in-memory checkpointer (`MemorySaver`) with the same thread ID across turns. This allows follow-up questions to use prior conversation context during the current Streamlit session. The history is not saved permanently: it is lost when the session ends or the app restarts, and a long conversation may eventually be limited by the model's context window.

## Interface

![image alt](https://github.com/Arshan-1/Ai-Agent-ChatBot/blob/9c65f66cc5c44cfddbc5d10ca7923bf18840e491/Screenshot%202026-12-28%20124250.png)
