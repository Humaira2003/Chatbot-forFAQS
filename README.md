faqs = {
    "What is CodeAlpha?": "CodeAlpha is a software development company focused on emerging technologies.",
    "What is AI?": "AI is Artificial Intelligence - machines learning to think like humans.",
    "How to apply for internship?": "You can apply via codealpha.tech website.",
    "What is Python?": "Python is a popular programming language for AI and development.",
    "What is Machine Learning?": "Machine Learning is a part of AI where machines learn from data.",
    "What is the duration of internship?": "The internship duration is 1 month.",
}

questions = list(faqs.keys())
answers = list(faqs.values())

vectorizer = TfidfVectorizer()
vectors = vectorizer.fit_transform(questions)

print("FAQ Chatbot - Type 'bye' to exit")

while True:
    us…
