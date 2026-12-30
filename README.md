# Quiz Game

A small browser quiz that asks five multiple-choice questions and scores your answers. Built with plain HTML, CSS, and JavaScript — no build step or dependencies to install.

## Features

- Start screen, question screen, and results screen
- Five questions covering geography, science, and programming
- Four answers per question
- Highlights the correct answer in green and a wrong pick in red
- Tracks the current question, score, and progress
- Result message based on your score:
  - 100% — Perfect! You're a genius!
  - 80% or higher — Great job! You know your stuff!
  - 60% or higher — Good effort! Keep learning!
  - 40% or higher — Not bad! Try again to improve!
  - Below 40% — Keep studying! You'll get better!
- **Restart Quiz** starts over from the first question
- Layout adjusts for screens under 500px wide

## Run it

Open `index.html` in a browser. The quiz runs entirely in the page, so it does not need an internet connection.

You can also serve the folder locally if you prefer:

```bash
npx serve .
```

Then open the URL printed in the terminal.

## Project structure

| File | Role |
| --- | --- |
| `index.html` | Page layout: start, quiz, and results screens |
| `styles.css` | Card layout, answer states, progress bar, and small-screen styles |
| `script.js` | Questions, scoring, screen changes, and answer feedback |

## How it works

1. **Start Quize** calls `startQuiz()`, which resets the score and shows the quiz screen.
2. `showQuestion()` fills the question text, builds one button per answer, and updates the progress bar.
3. Choosing an answer calls `selectAnswer()`. Further clicks are ignored until the next question. After one second the next question appears, or `showResults()` runs when the list is finished.
4. The results screen shows the score out of five and a message from the percentage. **Restart Quiz** calls `startQuiz()` again.

## Add a question

Add an object to the `quizQuestions` array in `script.js`:

```js
{
  question: "Your question here?",
  answers: [
    { text: "Wrong answer", correct: false },
    { text: "Right answer", correct: true },
    { text: "Another wrong answer", correct: false },
    { text: "Another wrong answer", correct: false },
  ],
}
```

The question count, progress bar, and max score all read from `quizQuestions.length`, so the new question is included automatically. Mark exactly one answer with `correct: true`.
