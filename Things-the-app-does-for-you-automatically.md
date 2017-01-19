# Assigns students to cross-grade one another

The app uses the [Scheduler add-on](https://elements.heroku.com/addons/scheduler) to periodically checks if there is any assignment that is closed (i.e. passed the deadline) but remain ungraded. If there is, the app will assign students to cross-grade one another.

The scheduler is configured in `config > schedule.rb`, which tells the app to run the `Assignment.grade_all` functions every 2 hours:

```
every 2.hours do
  runner "Assignment.grade_all"
end
```

`Assignment.grade_all` is defined in `app > models > assignment.rb`:

```
def Assignment.grade_all
  closed.ungraded.each do |assignment|
    assignment.assign_homework_doc_to_grader  
  end
end
```