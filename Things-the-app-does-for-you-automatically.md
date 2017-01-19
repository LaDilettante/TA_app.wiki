## Assigns students to cross-grade one another

The app uses the [Scheduler add-on](https://elements.heroku.com/addons/scheduler) to periodically checks if there is any assignment that is closed (i.e. passed the deadline) but remain ungraded. If there is, the app will assign students to cross-grade one another.

The scheduler is configured in `config > schedule.rb`, which tells the app to run the `Assignment.grade_all` functions every 2 hours:

```ruby
every 2.hours do
  runner "Assignment.grade_all"
end
```

`Assignment.grade_all` is defined in `app > models > assignment.rb`:

```ruby
def Assignment.grade_all
  closed.ungraded.each do |assignment|
    assignment.assign_homework_doc_to_grader  
  end
end
```

## Send notification emails

The app will send an email whenever:
- There is a new meeting posted (`meetings_controller.rb`)
- There is a new assignment posted (`assignments_controller.rb`)
- The student is assigned to grade someone (`homeworks_documents_controller.rb`)
- The student has a new grade (`homeworks_documents_controller.rb`)

## Disallow students to submit a homework passed the deadline

This is controlled in the `homeworks_documents_controller.rb`, specifically:

```ruby
before_action :stop_submitter_late_edit, only: [:edit, :update]
```
and 
```ruby
def stop_submitter_late_edit
  doc = HomeworkDocument.find(params[:id])
    if (Time.now > doc.assignment.deadline + 1.day) && !current_user?(doc.grader) && !current_user.teacher?
      flash[:error] = "You are not allowed to edit this document"
      redirect_to root_path
    end
end
```

The `if` conditional controls how much of a grace period the student has after the deadline. **Note:** The app may automatically assign students to cross-grade before the end of the grace period. You can either tell the scheduler to wait longer than every 2 hours, or to grade these late submissions by hand. (Currently I grade them by hand).

## Calculate late submission penalty

The policy is implemented in `app > models > homework_documents.rb` via

```ruby
after_create :calculate_penalty
```
and
```ruby
def calculate_penalty
  ...
end
```



