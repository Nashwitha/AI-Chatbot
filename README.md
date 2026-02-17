import re
import random

# Define response pairs: (pattern, [list of responses])
responses = [
    (r'hello|hi|hey', ['Hello! How can I help you?', 'Hi there!', 'Hey, what\'s up?']),
    (r'how are you', ['I\'m doing great, thanks!', 'Feeling fantastic!']),
    (r'bye|goodbye', ['Goodbye!', 'See you later!', 'Bye! Take care.']),
    (r'name', ['I am ChatBot, your AI assistant.', 'My name is ChatBot.']),
    (r'(.*) weather (.*)', ['It\'s sunny today!', 'Check a weather app for accurate info.']),
    (r'(.*)', ['Interesting. Tell me more.', 'I see.', 'Not sure I understand.'])
]

def match_pattern(message):
    message = message.lower()
    for pattern, resps in responses:
        if re.search(pattern, message):
            return random.choice(resps)
    return "Sorry, I didn't get that."

# Main chat loop
print("ChatBot: Hello! Type 'quit' to exit.")
while True:
    user_input = input("You: ")
    if user_input.lower() == 'quit':
        print("ChatBot: Goodbye!")
        break
    reply = match_pattern(user_input)
    print(f"ChatBot: {reply}")# AI-Chatbot
