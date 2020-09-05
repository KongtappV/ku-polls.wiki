## Iteration 1 Plan
**Goal**: a working web app that displays poll questions, allows a visitor to select a poll question and choose a response. Application correctly counts number of "votes" for each response and displays a summary of them for a selected poll question.

## Features
1. Display a page showing a list of current poll questions.
1. Each poll question has a publication date (starting date) and is not shown before the starting date.
1. Each poll question has a link to a page displaying the question and a list of choices. A visitor can select a choice to submit a vote, and his vote is recorded.
1. After voting, a visitor can see the total votes for each choice on a poll question.
1. Poll questions and choices are saved to a database.
1. Poll questions are created using the admin interface (no custom interface yet).

## Tasks

All tasks should be recorded on [Project Board for Iteration 1.](https://github.com/KongtappV/ku-polls/projects/1)

1. Create a task board on Github for this iteration, and enter tasks.
1. Create a polls application with `Question` and `Choice` model classes (Tutorial part 2).
1. Design the UI and navigation. We need:
     - home page (index) displays a list of poll questions with links to each question
     - question detail page displays poll question and list of choices with a way of selecting a choice
     - results page displays vote totals for a particular question, with navigation links
1. Implement the view for home page and start of question detail page (Tutorial part 3)
1. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
1. Write Unit Tests (Tutorial part 5)
    - test that question is not displayed before starting date (`pub_date`)
    - test that question is displayed after the `pub_date`
    - test that index page displays correctly even if no poll questions available
    - test that "votes" are counted correctly - this is not in the tutorial
1. Add CSS styling (Tutorial part 6)
1. Add at least 2 interesting questions to the application.
    - Delete "what's up" question.

## Evaluation Criteria
1. Application runs, displays list of current poll questions, allows voting on a question, shows vote totals for each answer to a question.
1. Application passes all unit tests.
1. All navigation links work correctly.
1. Application has some CSS styling and text is easy to read.
1. Application has at least 2 interesting questions. No dumb questions like "What's up?", "How do you feel?".
1. All code committed to Github on `iteration1` branch and merged into `master`.
## Retrospective and TA Suggestions
to be added.