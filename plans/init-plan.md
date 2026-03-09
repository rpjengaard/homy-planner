## Data storage
Use Supabase (free plan)
(login: github user rpjengaard)

## Claude Planning Prompt (init)
I want to create a ios app that my family can install on their iPhones. We need the app to plan and keep track of household chores like vacuuming, walking the dog, etc. Users marked as "admin" should be able to create new chores with informations like this:

1. title
2. description
3. created date (automatically)
4. due date (set by user: today, tomorrow, weekend, pick a date)
5. task assigned to (either a user from the user-table or "can be done by everybody")
6. doneBy (userId of the user that marked the task as done)

It should be possible to create recurring tasks like:
- every day
- every 2nd day
- every weekend
- every day of the week (check what weekdays it should repeat)

The admin users should have a dashboard where they can see all planned tasks for the week (week starts monday) and what the status is (is it done, if so by who?).

If a user misses a task, admins should be notified at 18:00 every day)

The data-storage should be Supabase (i can add api-key when needed). Please create the needed tables and connections to the app.

Also create a signup-flow to be presented the first time a user logins in. Signup using the users Apple Account.

The app should look like it was a app made by Apple.
