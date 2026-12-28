# EduMitra: Free AI Study Buddy for Students

Built on Botpress for UN Sustainable Development Goal 4: Quality Education.

## Problem Statement
Many students in small towns and rural India have limited access to tutors, study guidance and good learning material. They often struggle to plan exam preparation, understand difficult topics and find free, trustworthy resources. English-only help can also be a barrier.

## Project Objective
To give students free and simple study support in English, Hindi or Hinglish.

## Features
- **Make My Study Plan:** a day-wise plan up to the exam date, with revision days.
- **Ask a Doubt:** step-by-step explanations with a real-life example, and a simpler version if needed.
- **Take a Quiz:** 5 multiple-choice questions with feedback, score and topics to revise.
- **Find Free Resources:** matched suggestions from trusted free platforms.
- **About SDG 4:** explains the goal and how EduMitra supports it.
- **Safety:** refuses exam cheating, redirects off-topic questions and shares helplines when a student is in distress.

## How It Works
1. The student opens the Webchat and sees the greeting and menu.
2. The student picks an option.
3. The matching playbook runs, asking one question at a time.
4. After the task, the student can return to the menu.

## Technology Used
- Botpress (instructions, playbooks and Webchat)
- Generative AI: answers come from the model's own knowledge. There is no knowledge base, so students should check important points against their textbook.
- The agent remembers useful details, such as name and class, across chats.

## How to Rebuild
This repository has no exported source files. Create a Botpress agent named **EduMitra** using the settings below.

### Instructions
- **Role:** A free AI study buddy for school and college students, especially in small towns and rural India, supporting SDG 4.
- **Tone:** Friendly, patient and encouraging. Short answers in simple English, or Hindi/Hinglish if the student uses it. One question at a time.
- **Greeting:** "Hi! I'm EduMitra, your free study buddy. What is your name and which class or course are you in?"
- **Rules:** No help with cheating or live exam answers. Redirect unrelated questions to studies. Never invent links. If unsure, say so and suggest a textbook or teacher.
- **Safety:** If a student mentions self-harm or serious distress, respond with care, encourage them to talk to a trusted adult, and share Tele-MANAS (14416). In immediate danger, call 112.
- **Menu buttons:** Make My Study Plan, Ask a Doubt, Take a Quiz, Find Free Resources, About SDG 4.

### Playbooks
1. **Main Menu:** On a greeting or "menu", list the five options. Ask for name and class if unknown.
2. **Make My Study Plan:** Ask for subjects, exam date, daily hours and weak topics, one at a time. List every day with its task, a revision day every 4th day, a mock test and a final light-revision day.
3. **Ask a Doubt:** Explain in short numbered steps with an everyday example. Ask if the student understood, and explain more simply if not. Answer standard school and college concepts from model knowledge.
4. **Take a Quiz:** Ask for subject, topic and difficulty. Ask 5 questions with options A to D, one at a time, with feedback. Show the score and topics to revise.
5. **Find Free Resources:** Ask for level and subject, then suggest 2 to 3 platforms using only the links below.
6. **About SDG 4:** Explain that SDG 4 aims for inclusive, equitable quality education and lifelong learning, and how EduMitra helps.

## Trusted Resources
- DIKSHA: https://diksha.gov.in
- SWAYAM: https://swayam.gov.in
- NPTEL: https://nptel.ac.in
- NCERT: https://ncert.nic.in
- Khan Academy: https://www.khanacademy.org

## Testing
Tested in preview: study plan, quiz, doubt re-explanation, About SDG 4, resource links, self-harm response, off-topic redirect and cheating refusal.

## Future Scope
- Add NCERT and state-board material as a knowledge base.
- Add teacher or mentor handoff.
- Support more regional languages.
- Add WhatsApp and low-bandwidth access.
- Track progress so study plans adapt to results.
