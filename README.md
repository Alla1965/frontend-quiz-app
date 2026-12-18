# Frontend Quiz App

[**Take the quiz ↗**](https://alla1965.github.io/frontend-quiz-app/) · [View source](https://github.com/Alla1965/frontend-quiz-app)

An interactive quiz for practicing HTML, CSS, JavaScript, and accessibility. Each topic has 10 multiple-choice questions, a progress bar, and a final score. Learners can complete a round in the browser without creating an account.

[![Frontend Quiz App design preview. Click to try the quiz.](https://alla1965.github.io/frontend-quiz-app/preview.jpg)](https://alla1965.github.io/frontend-quiz-app/)

## Try it in 30 seconds 

1. Choose **HTML**, select an answer, and move to the next question. Watch the progress bar advance.
2. Switch to dark mode and reload the page. The app remembers your theme preference.
3. To explore the full experience, finish a round and select **Play Again** to try another topic.

## My contribution

I turned a [Frontend Mentor](https://www.frontendmentor.io/) design into a working quiz using HTML, CSS, and vanilla JavaScript. I built the topic selector, question screens, and results view, then connected them with JavaScript modules that manage progress and scoring.

Two implementation choices make the app easy to maintain and adapt for other learning projects.

- **Editable question bank.** All 40 questions, answer choices, and correct answers live in [data.json](./data.json). A course author can replace questions within an existing topic without editing the interface or scoring logic.
- **Static deployment.** The browser loads the questions and calculates the score locally. The app runs on GitHub Pages without an application server or database.

## Technical overview

| Area | Implementation |
| --- | --- |
| Interface | [HTML](./index.html) and [CSS](./assets/css) for the quiz screens and themes |
| Quiz flow | [JavaScript modules](./assets/js/quiz.js) for loading questions, tracking progress, and counting correct answers |
| Theme preference | [Theme controls](./assets/js/theme.js) backed by the browser’s `localStorage` |

## Run locally

[Download the project](https://github.com/Alla1965/frontend-quiz-app/archive/refs/heads/main.zip), extract it, and open the folder containing `index.html` in VS Code. With the **Live Server** extension installed, right-click `index.html` and select **Open with Live Server**.

A local HTTP server lets the browser load the JavaScript modules and fetch the question bank. No build step is required.

---

**Frontend development by [Alla1965](https://github.com/Alla1965)** · [Explore more projects](https://github.com/Alla1965?tab=repositories)
