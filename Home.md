# DEVLOG

Here you can find all the updates we made throughout the development of the developer journal app, meetings we had, ADRs we made, motivational posts, and some reflections on work done.

---

## Week 1

### 2024-05-17

**Daniil:**  
We kicked off the project today! 🎉 Set up our GitHub repo and organized our first meeting to discuss the project scope and initial tasks. Decided to split into two teams: one for the task-list feature and another for the journal feature. Feeling pumped and ready to go!

### 2024-05-18

**Matthew:**  
Started setting up automations for the repo. Got the CI/CD pipeline going and configured E2E testing with Cypress. Automations are looking smooth. Also, introduced an auto-labeller for our issues to keep everything organized. 🚀

**Andrew:**  
Initiated Codacy for static code analysis. It's catching all the little things we might miss. Also, set up a Kanban board in GitHub Projects to keep track of our tasks. Productivity is key!

### 2024-05-19

**Wilson:**  
Made our first Architecture Decision Record (ADR) today. Decided on the tech stack and the initial structure for our app. It feels good to have a clear direction. Also, started working on the skeleton HTML and CSS for the monthly view. Almost done with it!

### 2024-05-20

**Daniil:**  
Completed the skeleton HTML + CSS for the monthly view. 🎨 It’s looking pretty neat. Moved on to creating the pop-up modal for task creation and editing. We’re making good progress!

**Matthew:**  
Implemented the taskbar for both the journal and task-list layouts. The task-list now shows upcoming tasks for the week, and the journal displays high-importance completed tasks from the past month. Added functionality to add tasks with a title input and a plus sign. Check it out! 🔧

### 2024-05-21

**Andrew:**  
Finished the JSON parser for task data management. It reads from `taskdata.json` and updates it on every edit and save action. If the file doesn’t exist, it creates one with some initial values. This should keep our data handling seamless. 🗂️

**Wilson:**  
Had another team meeting to review progress and discuss next steps. Everyone's pretty happy with how things are moving along. Shared some memes to keep the spirits high! Here’s a classic one:

![Motivational Meme](https://i.imgflip.com/4/30b1gx.jpg)  

### 2024-05-22

**Daniil:**  
Completed the pop-up modal for creating and editing tasks. It’s fully functional and looks great. Added input fields for title, date, time, color options, importance, description, and notes. We’re ready for the next feature!

**Matthew:**  
Started working on the integration tests for our new features. Ensuring everything works together as expected. It’s been a productive week, and I’m excited about the progress we’ve made. 💪
