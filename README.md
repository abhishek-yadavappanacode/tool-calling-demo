# Order Status Tool-Calling Demo

A tool call is the model asking your program to run a function. The model returns a function name and JSON arguments, your code runs the function, and the result is sent back so the model can write the final answer.

## Run
1. Create a free key at https://console.groq.com/keys
2. python -m venv .venv
3. .venv\Scripts\activate
4. pip install -r requirements.txt
5. Put GROQ_API_KEY=your_key in a file named .env
6. python main.py
