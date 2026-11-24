# PTE Mock Test Upgrade 10 — Scorecards / Submit Next / Auto Speaking

## Updated files
- `full-mock.html` — question submission, auto-recording, score previews, cumulative / topic scores, optional learning resources
- `Google-Apps-Script/Code.gs` — saves skill-wise practice percentages to Mock Test Results and Mock Test History

All other files are retained from the supplied Upgrade 9 project for compatibility.

## Deployment
1. Back up the currently deployed GitHub website and Google Apps Script project.
2. Upload the ZIP's complete website files, or minimally replace `full-mock.html` in GitHub Pages.
3. In Google Apps Script replace Code.gs with the bundled version. Keep existing Bridge.html / Teacher.html unless your project differs.
4. Deploy → Manage deployments → Edit → New version → Deploy. Verify the website's Apps Script URL points to this deployment.
5. Hard-refresh the website and log in as a student. Start a speaking, reading, writing, and listening mock and check Google Sheets tabs after completion.

## Behaviors and limits
- `Submit Next` submits the current question, updates previous-question, cumulative and current-topic practice scorecards, and advances; at a section boundary a checkpoint review appears.
- For speaking, recording is requested at the end of the preparation period (or audio playback). Browser microphone permission / autoplay restrictions apply. Manual Start Speaking remains available.
- Reading and most Listening tasks use a shared timer; suggested pacing does not force question submission.
- Template images, reference transcripts and solutions are shown from each question's existing fields only when present; toggles remain available.
- Objective questions with answer keys receive task-specific practice marks. Open speech/writing responses with usable transcript/text AND reference are given a labelled provisional length/reference-coverage estimate. This is NOT official PTE scoring and cannot measure pronunciation, fluency, grammar or substantive writing quality. Responses without sufficient evidence show Pending evaluation, never a misleading zero.
- Google Sheets section percentages are CLIENT-SUPPLIED PRACTICE averages and are not server-verified or official exam marks.
- Existing unfinished cloud attempts may need to be reset or completed so the updated answer-submission state is consistent.

## Test checklist
- Objective Reading MCQ: correct and incorrect answer; Submit Next should show previous score and cumulative percentage
- Repeat Sentence: finish audio → beep → auto microphone request → live transcript or Pending when unavailable
- Describe Image: optional template/solution toggle, prep → mic → transcript estimate
- Writing Essay: template and solution optional; provisional practice result or Pending
- Listening: audio and objective response; shared timer; per-question score
- Switch from Speaking to next full-mock section and confirm section review
- Finish and check `Mock Test Results` and `Mock Test History` tabs for skill-wise practice percentages
