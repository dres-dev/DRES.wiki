# Downloading Results

After a competition run, DRES provides download endpoints to export results. These are accessible to admin users from the **Evaluation Runs** view in the UI, or directly via the API.

---

## Score CSV

Downloads a CSV file containing the score for each team on each task.

```
GET /api/v2/download/evaluation/{evaluationId}/scores
```

**Response format (`text/csv`):**

```csv
startTime,task,group,team,score
1718000000000,"Task 1","KIS Tasks","Team Alpha",850.0
1718000120000,"Task 2","AVS Tasks","Team Alpha",620.0
...
```

| Column | Description |
|--------|-------------|
| `startTime` | Unix timestamp (ms) when the task started |
| `task` | Name of the task |
| `group` | Task group the task belongs to |
| `team` | Team name |
| `score` | Final score for that team on that task |

---

## Full Evaluation Export

Downloads the complete evaluation structure as JSON, including all tasks, submissions, and verdicts.

```
GET /api/v2/download/evaluation/{evaluationId}
```

This is useful for post-hoc analysis or archiving a completed run.

---

## Full Template Export

Downloads the evaluation's template structure (task groups, task types, tasks) as JSON.

```
GET /api/v2/download/template/{templateId}
```

---

## Authentication

Both endpoints accept either an admin or a participant session — they are not admin-only. Authenticate via session cookie or pass a `session` query parameter:

```
GET /api/v2/download/evaluation/{evaluationId}/scores?session={sessionToken}
```
