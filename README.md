# Auto Job Applier - LinkedIn

A local, key-free job agent that signs in to LinkedIn in a real Chrome
window, searches for roles that match a stored resume, scores every opening
against the resume with an ATS-style matcher, tailors a resume for the ones
that score high enough, and applies - with a human in the loop for anything
it cannot safely decide on its own.

**Nothing here needs an API key and nothing leaves this machine.**

## The problem it solves

Applying to jobs one at a time is slow and repetitive: read the description,
decide whether it fits, rewrite the resume for it, fill the form, send the
message. Most of that work repeats.

This agent does the repetitive part:

1. **Search** several role and location combinations.
2. **Score** every opening against the Master Resume - skills, keywords and
   experience - so the weak matches are filtered out before any time is
   spent on them.
3. **Tailor** a resume for the ones that score above the threshold.
4. **Apply**, then log what happened so the result can be checked.

## How it works

| Step | What happens |
|---|---|
| Sign in | A real Chrome window opens and signs in with the stored credentials. If the site shows a CAPTCHA or asks for a code, the window stays open and the step is finished by hand. |
| Discover | Roles and locations are searched; each opening is read and scored. |
| Match | The ATS matcher compares the job text with the resume and gives a score plus the reasons behind it. |
| Tailor | A resume is rebuilt for that one job - the summary, the skills and the bullet order change to fit the description. |
| Apply | The form is filled, the tailored resume uploaded, and any question the agent cannot answer from the stored profile is reported instead of guessed. |
| Record | Every application is stored with its status, so nothing is applied to twice. |

## Safety rules the agent follows

- It only applies where the match score clears the threshold.
- It never invents an answer to a question it cannot resolve - it reports
  the question and stops.
- It never sends the same application twice.
- It keeps a daily cap so the account is not hammered.
- The password is read from `agent/credentials.json` and is never written
  into a log, a database or the frontend.

## Requirements

- Python 3.9 or newer
- Google Chrome installed
- Playwright (`pip install playwright`)

## Running it

```bash
python agent.py login          # sign in and open the browser
python agent.py discover       # find and score openings
python agent.py apply          # apply to everything above the threshold
python agent.py status         # what the agent knows so far
```

## Configuration

- `agent/credentials.json` - the account details (keep this private).
- `agent/config.py` - the daily caps, the score threshold and the delays
  between actions.
- `data/` - the database, the generated resumes and the execution log.

## Screenshots

The dashboard at `http://127.0.0.1:8765/` shows the pipeline live: what was
discovered, what was scored, what was applied, and what needs a human.

## Licence

MIT - see [LICENSE](LICENSE).
