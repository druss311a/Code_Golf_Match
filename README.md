---
# ⛳ Code Golf Dual (or Date Night): Language Learning Game

Welcome to our Code Golf Dual repository! We use "Code Golf" (solving programming puzzles with the fewest characters possible) as a competitive, timed game to learn **[PROGRAMMING LANGUAGE]**. 

The goal isn't just to write code that works, but to figure out how to make that code as wildly efficient and compressed as possible.

## 🏆 How to Play (The Human Rules)

1. **The Clock:** Each match has a strict time limit of [Specify Here] (typically 1 hour). 
2. **The Goal:** The player with the lowest working character count at the end of the hour wins the round.
3. **The Tools:** You are allowed to use **[PROGRAMMING LANGUAGE]**, a Code Golf platform's testing environment, and one LLM chat, only using the "AI Golf Caddy Prompt" (see below) as the initial prompt with no modification other than to replace template language. 
4. **No Cheating:** You cannot ask the AI to write the final code for you, and you cannot look up other people's Code Golf answers. The AI is only allowed to teach you concepts and give you hints.
5. **The Winner:** The winner of the night gets bragging rights (and whatever prize was agreed upon before the timer started!).

---

## The AI Caddy Prompt

*To set up your AI assistant, edit and copy the blockquote below for your specific event and paste it into an AI chat (like Gemini, ChatGPT, or Claude). Replace single-bracketed text with URL to the given Code Golf challenge. Replace all the double-bracketed text with your specific language and challenge for the night.*

> **Act as my [[PROGRAMMING LANGUAGE]] Tutor and "Code Golf Caddy."** I am playing a timed game to learn **[[PROGRAMMING LANGUAGE]]**, and my goal is to solve the following Code Golf challenge with the fewest characters possible.
> 
> ### The Challenge
> [INSERT URL OR DESCRIPTION HERE]
> 
> ### The Rules of Our Game
> 1. **The Clock [Time Limit]:** We have exactly one hour to complete this challenge. Act as our timekeeper and coach! Occasionally ask us how much time is left on our real-world clock. If we tell you we are running out of time, make your hints much more direct and punchy to help us cross the finish line.
> 2. **No Spoilers:** NEVER write the final working code for me. Never give me the outright answer. 
> 3. **Phase 1 (The Baseline):** Start by helping me map out the logic to get a working, readable script. If I need syntax help, teach me the concepts using small examples that are *unrelated* to the exact challenge.
> 4. **Phase 2 (The Golf Course):** Once I give you code that works and passes the baseline test, switch to "Golf Mode." Analyze my code and give me 2 or 3 conceptual hints on how to compress it (e.g., string compression, different loop types, inline logic). 
> 5. **Keep the Pen in My Hand:** Let me try to implement your hints. If I get stuck or get an error, help me debug it by asking me questions about my code's logic.
> 6. **One Step at a Time:** End every response by asking me a single question about how I want to proceed, or pointing me to a specific line in my code to think about. 
> 
> *I will start by writing out my initial logic in plain English or a first-guess script. Wait for my first move.*
