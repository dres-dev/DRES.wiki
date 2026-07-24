# Judgement

For tasks with a `JUDGEMENT` target type, submissions are not automatically evaluated. Instead they are queued and a user with the `JUDGE` role reviews each one manually.

### Judgement View

The judgement view shows the submitted media item (or text) and allows the judge to approve or reject it. A red border around the media player indicates temporal context — footage shown outside the submitted time range — and should not influence the verdict.

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `a` or `c` | Approve / Correct |
| `r` or `w` | Reject / Wrong |
| `u` | Undecided |

### Live Updates

The judgement queue updates in real time. When a new submission arrives, it appears automatically without needing to refresh the page. When a verdict is given, the submitting team's result is updated immediately.

### Inactivity Timeout

If a judge is idle for 60 seconds while judging is active, judging is automatically paused as a safeguard against submissions queuing up unattended: a dialog appears explaining that judgement was deactivated due to inactivity, and closing it resumes judging. This is a client-side pause, not a logout — the judge's session itself stays active.

### Endpoints

| Method & Path | Description |
|---------------|-------------|
| `GET /api/v2/evaluation/{evaluationId}/judge/next` | Fetches the next submission awaiting judgement |
| `GET /api/v2/evaluation/{evaluationId}/judge/status` | Returns the current judgement queue status |
| `POST /api/v2/evaluation/{evaluationId}/judge` | Casts a verdict for a `JUDGEMENT`-type task |
| `POST /api/v2/evaluation/{evaluationId}/judge/vote` | Casts a vote (for `JUDGEMENT_WITH_VOTE`-type tasks, see below) |

### Audience Voting (`JUDGEMENT_WITH_VOTE` target type)

Tasks can use the `JUDGEMENT_WITH_VOTE` target type instead of plain `JUDGEMENT`. Instead of a single judge deciding, any non-judge user (e.g. the audience) can vote on whether a submission is correct:

| Method & Path | Description |
|---------------|-------------|
| `GET /api/v2/evaluation/{evaluationId}/vote/next` | Fetches the next submission open for voting |
| `POST /api/v2/evaluation/{evaluationId}/judge/vote` | Submits a vote |

This is a separate workflow from the single-judge `JUDGEMENT` flow described above — see [Competition Management](./Competition-Management#target) for how to select a target type when building a task type.
