# Development and Deployment of a 'Chat with LLM' Application Using the Gradio Blocks Framework
## AIM:
To design and deploy a "Chat with LLM" application by leveraging the Gradio Blocks UI framework to create an interactive interface for seamless user interaction with a large language model.

## PROBLEM STATEMENT:
To develop and deploy a Chat with Large Language Model (LLM) application using the Gradio Blocks framework and Google Gemini API. The application should allow users to enter questions, receive AI-generated responses, maintain conversation history, and clear previous conversations.

## DESIGN STEPS:

STEP 1: API Configuration and Initialization
STEP 2: Chatbot Development
STEP 3: Interface Design and Deployment

## PROGRAM:
### Name: Priyadharshini S
### Register number: 212225230218
```python

# Step 1: Import Required Libraries
import gradio as gr
import os
from dotenv import load_dotenv
from google import genai

# Step 2: Load Gemini API Key
load_dotenv(".env", override=True)

api_key = os.getenv("GEMINI_API_KEY")

if not api_key:
    raise ValueError("Gemini API Key not found. Check your .env file.")

# Step 3: Initialize Gemini Client
client = genai.Client(api_key=api_key)


# Step 4: Define Chat Function
def chat_with_gemini(message, history):

    history = history or []

    if not message.strip():
        return history, ""

    # Prepare conversation history
    contents = []

    for item in history:
        contents.append({
            "role": "model" if item["role"] == "assistant" else "user",
            "parts": [{"text": item["content"]}]
        })

    # Add current user message
    contents.append({
        "role": "user",
        "parts": [{"text": message}]
    })

    # Generate Gemini response
    try:
        response = client.models.generate_content(
            model="gemini-3.5-flash-lite",
            contents=contents
        )

        answer = response.text or "No response generated."

    except Exception as e:
        answer = f"Sorry! Something went wrong: {str(e)}"

    # Update conversation history
    history.append({
        "role": "user",
        "content": message
    })

    history.append({
        "role": "assistant",
        "content": answer
    })

    return history, ""


# Step 5: Define Clear Chat Function
def clear_chat():
    return [], ""


# Step 6: Create Gradio Blocks Interface
with gr.Blocks() as demo:

    gr.Markdown("# Chat with LLM")
    gr.Markdown("Ask your questions to Gemini AI!")

    # Chatbot component
    chatbot = gr.Chatbot(label="AI Assistant")

    # User message textbox
    msg = gr.Textbox(
        placeholder="Ask me anything...",
        label="Your Message"
    )

    # Clear Chat button
    clear = gr.Button("Clear Chat")

    # Submit user message
    msg.submit(
        chat_with_gemini,
        inputs=[msg, chatbot],
        outputs=[chatbot, msg]
    )

    # Clear conversation
    clear.click(
        clear_chat,
        outputs=[chatbot, msg]
    )


# Step 7: Launch Application
demo.launch()
```
## OUTPUT:

<img width="1177" height="632" alt="llm" src="https://github.com/user-attachments/assets/87c04d9e-c93a-4441-97dc-b597418c4bfe" />

## RESULT:
Thus, the Chat with LLM application was successfully developed and deployed locally using the Gradio Blocks framework and Google Gemini API. The application successfully generates AI responses, maintains conversation history, and provides a Clear Chat option.
