This page documents "surprising" stuffs and the historical reason behind them.

## Students can't assign a grade to one another

Originally, the grader can upload a graded file AND assign a grade. The assigned grade is penalized if the submission is late, then posted on the submitter's profile. The grading process is thus 100% automated.

However, during the semester it was decided that the TA should assign the grade after reviewing the student grader's comments.

This policy is reflected in the fact that the grader's edit form (`app > views > homework_documents > _grader_edit.html.erb`) does not have a field to enter grade, while the teacher's edit form (`app > views > homework_documents > _teacher_edit.html.erb`) does.

## Students don't get emails

As each student signs up, you'll need to go to the app on your Heroku account (dashboard.heroku.com) and make sure that all users are activated.

## Changing TA names

In a number of places on the site, the most recent TAs name will come up (for instance, on the "Misc info" site and as the signatory to emails sent by the app). In order to change this, simply:

* Search for a character string of the TAs name in the master folder for the app code that you've cloned to your machine to edit
* Change the TA name in each file that comes up
* Push the changes to Heroku