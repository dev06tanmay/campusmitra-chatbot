# Student Support Chatbot

A simple chatbot for college students that answers common questions about fees, exams, scholarships, hostel, attendance, library, placements and study tips. It understands Hindi, English and Hinglish.

## Why I made this
Students often have the same questions again and again and have to stand in queues or wait for the office to open. This chatbot gives quick answers any time of the day.

## Features
- Keyword-based intent matching (NLP basics)
- Handles small spelling mistakes
- Remembers the last topic for follow-up questions
- Quick-question buttons
- Works on mobile and desktop, with dark mode
- No server or internet API needed: runs fully in the browser

## How it works
1. The user's message is cleaned and split into words.
2. Each word is compared with keywords of every topic (with a small spelling-error tolerance).
3. The topic with the highest score gives the reply.
4. If nothing matches, the bot shares the helpdesk contact.

## Tech Stack
HTML, CSS, JavaScript

## How to Run
Download `index.html` and open it in any browser.

## Customize
Edit the `CONFIG` and `INTENTS` sections at the top of the script in `index.html` to add your college details or new topics.

## Future Scope
- Connect to a real database / student portal
- Voice input
- Support for more languages

## Author
Tanmay Dev · ECE 3rd Year · 2400320310189
