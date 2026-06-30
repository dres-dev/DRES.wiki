## Run Management

A competition run is created from a competition template. Once created, it can be started and managed from the **Evaluation Runs** view in the DRES frontend.

### Starting a Run

From the Evaluation Runs list, click the play button next to a run to open the admin view. From here the operator can:

- Start and end the overall run
- Select which task to run next
- Start and end individual tasks
- Increase or decrease the time remaining on the current task

### The Run Viewer

The run viewer is the main display shown to participants and observers during a competition. It shows:

- The current task's query hints (image, video clip, or text) as they are revealed over time
- The scoreboard, updated live as submissions arrive
- Recent submissions for the current task

The viewer updates in real time — there is no need to refresh the page. When a submission arrives or the task state changes, all connected viewers are updated automatically via WebSocket.

### Scoreboard

The scoreboard displays team scores and updates live during a task. There are two views:

- **Task group view** — shows scores for the current task group only
- **Competition overview** — shows a stacked breakdown of scores across all task groups

### Score History

The score history page (`/run/{evaluationId}/scores`) shows a time-series graph of how each team's score developed over the course of the competition. A scoreboard can be selected from the dropdown to switch between different score groupings.

### Judgement

For tasks with a `JUDGEMENT` target type, submissions are not automatically evaluated — they are queued for a human judge to review. See the [Judgement](./Judgement) page for details.
