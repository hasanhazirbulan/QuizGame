# QuizGame

## Project retrospective

**Problem.** A quiz needs timing, answer selection and feedback.

**Engineering decision & trade-off.** Use Swing event handlers, timer and fixed question bank.

**What changed / evidence.** Source defines four questions, ten-second timer and score state; runtime testing not verified. See [project source](Quiz/src/Quiz.java).

**What I would do differently today.** Separate quiz logic, verify question answers and test timeouts and scoring.

