improvements/features to implement:
- More extensive inventory system including items used and laundry
- Utilise room housekeep status for clarity (instead of just booking status)

Basic system:
-	3 list of objects: tasks, rooms and employees. Each task is stored in the master task list, while room and employee objects store relevant task obj references.
-	A task is assigned to a room and an employee. On task creation/assignment and completion, action (data modification eg inventory change) is done. For example task type housekeep-checkout by default changes booking status of room to unavailable, and on completion changes inventory based on room type.
-	Tasks are displayed in the master task list as well as the room and employee list pages. (idea is for employees to have access to limited/smaller list of data/ external app to check off tasks themselves) Green button is to complete the task.
-	Task pane: used to create tasks. Room number, employee chosen and task type are necessary inputs. On task assignment/completion, a notification will appear. Clicking on it opens up the action panel.
-	Action panel: modify currently done action(by task assignment or completion) and if is task assignment, modify action done on task completion.

Other features:
-	Actions Config page: create custom tasks with actions (for only on completion not assignment). To use the custom task set task type to other and type in the specific custom task name. The custom task name set when task type is others can be any name, will just create a task without any actions (assignment or completion).
-	Inventory Ressuply page: create orders and track all orders done, marking them complete after done.
-	Room type data page: see and modify room type inventory change (for on housekeep checkout)
-	These 3 pages use a simpler inventory modification input system that verifies your input on enter/unfocus.
