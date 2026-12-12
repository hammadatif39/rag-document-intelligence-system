1. Transformers
Transformers are a neural network architecture introduced in 2017 that revolutionized natural language processing. Unlike older models that read text one word at a time, Transformers process entire sentences simultaneously using a mechanism called self-attention, which weighs how important every word is relative to every other word in the sentence.

Practical Example: In the sentence "The bank of the river was flooded," self-attention links "bank" to "river" so the model knows it means a riverbank, not a financial institution.

2. BERT vs GPT
Both are built on the Transformer architecture, but they use different parts of it:

BERT (Encoder-only): Reads text bidirectionally (left-to-right and right-to-left at the same time), making it ideal for understanding and classifying existing text. Example: Sentiment analysis, search engines, or classifying support tickets.

GPT (Decoder-only): Reads text left-to-right and predicts the next word one token at a time, making it ideal for generating new text. Example: Chatbots, code generation, and writing summaries.

3. LoRA (Low-Rank Adaptation)
Fine-tuning a massive LLM normally requires updating billions of parameters, which is expensive and slow. LoRA freezes the original model weights and injects tiny, trainable "adapter" matrices into the model's layers. This reduces the number of trainable parameters by up to 99%, allowing developers to fine-tune large models on a single consumer GPU.

Practical Example: Adapting an open-source model like Llama to write medical notes on a single Google Colab GPU instead of a multi-GPU server cluster.

4. RAG vs Fine-Tuning
RAG (Retrieval-Augmented Generation) keeps the LLM unchanged and feeds it relevant external documents at query time. Use RAG when your data changes frequently or when you need accurate citations from private files. Example: A company HR chatbot answering questions from an updated employee handbook.

Fine-Tuning permanently updates the model's internal weights using a training dataset. Use fine-tuning when you want to change the model's behavior, tone, or specialized format rather than just giving it new facts. Example: Training a model to always output strict legal JSON or speak in a specific brand voice.

5. AI Agents
A traditional LLM chatbot only responds when prompted—it takes text in and gives text out. An AI Agent uses an LLM as its "brain" to reason, plan multi-step tasks, remember past actions, and autonomously use external tools (like web search, calculators, APIs, or databases) to achieve a goal.

Practical Example: A traditional chatbot can tell you how to book a flight; an AI agent can search flight APIs, compare prices against your budget, check your calendar for conflicts, and book the ticket for you.
