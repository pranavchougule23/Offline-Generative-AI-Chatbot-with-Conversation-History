**Offline Generative AI Chatbot with Conversation History**

Overview
A terminal-based generative AI chatbot that runs a locally saved language model on the CPU. It uses the Hugging Face Transformers library and keeps a limited amount of recent conversation history so follow-up questions can use earlier context.

Model
- Model ID: HuggingFaceTB/SmolLM2-360M-Instruct
- Local model directory: smollm2_model
- Execution device: CPU

Technologies Used
- Python
- PyTorch
- Hugging Face Transformers

Features
- Downloads the tokenizer and model from Hugging Face.
- Saves model files locally.
- Loads the model with local-only loading enabled.
- Uses a system prompt to guide the chatbot to explain concepts in simple English and provide examples.
- Generates responses with configurable sampling parameters.
- Supports conversation history, /reset, and /exit commands.
- Limits the amount of history passed into generation and bounds the running chat history.

Setup
Install the packages used by the notebook. The notebook installs CPU PyTorch from the PyTorch CPU package index and installs Transformers:
pip install --upgrade pip
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install --upgrade transformers

How to Run
1. Open Offline Generative AI Chatbot with Conversation History .ipynb in Jupyter Notebook or JupyterLab.
2. Run the installation cell.
3. Run the model-download cell. This step requires an internet connection and saves the model and tokenizer to smollm2_model.
4. Run the model-loading and chatbot-function cells.
5. Run the final cell to start chatting in the notebook terminal/input area.

After the model has been downloaded, the notebook loads it with local_files_only=True, so the model-loading step uses the local files rather than downloading them again.
Chat Commands
- /reset — clear the current conversation history.
- /exit — stop the chatbot.

Important Configuration
- MAX_NEW_TOKENS controls the maximum number of newly generated tokens.
- MAX_HISTORY_MESSAGES controls how many recent history messages are included in the model input.
- The generation settings include temperature, top-p sampling, and repetition penalty.

Limitations
- The notebook runs on CPU, so response speed depends on the computer's hardware.
- The model is relatively small; responses may be incomplete or inaccurate.
- Conversation history is held in memory for the current session and is not saved as a persistent chat log.
- The initial model download requires an internet connection.
