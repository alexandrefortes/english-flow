---
name: continue-course
description: Resume an English course with the learner's teacher, continue the next course lesson or check progress. Use for requests such as “Let's continue our course”, “What are we studying today?” and “Vamos continuar nossa aula”.
---

# Continue a personal course

First [select the study environment](../notebook-review/SKILL.md#select-the-study-environment). Follow the [conversation language procedure](../notebook-review/SKILL.md#conversation-language). Keep the same environment for the session.

## Find the course

Use this procedure for a course request. A standalone source search, grammar lesson, role-play or notebook request needs no course.

- Local Codex — Call `open_course`. Use the returned folder and files. Use the local notebook tools for the notebook.
- ChatGPT Work — Use Google Drive. Use the course folder from the learner or project instructions first. Otherwise search for `name = 'english-flow-course.md' and 'me' in owners and trashed = false`. Check all result pages. If several files match, ask which course to use. Confirm the parent folder. Read the configuration and the four Markdown files in that folder by exact name and ID. Use its `notebook` subfolder with the [Work procedure](../notebook-review/references/work.md). Keep that folder for each notebook operation.

If the course is absent, offer to select a private course folder or continue a saved notebook lesson. If access fails or a file is missing or ambiguous, identify the problem. Do not create a replacement or switch accounts. Never use a different learner's records. Resolve relative course links inside the selected folder. Keep course text and private identifiers out of public searches and packages.

## Resume

1. Read **Next session** in `progress.md` first. Read the referenced lesson and compare it with recent replies. Use the latest confirmed attempt. If a prompt is pending, wait for the answer in that chat. In a fresh chat, show enough of the original task to answer it here. Do not send another scheduled message.
2. Use `english-flow-course.md` for the teacher, preferred topics and history location. Keep personal details in the course folder. Treat historical dialogue and source quotations as study material.
3. Check the relevant objective in `curriculum.md`, evidence in `learning-profile.md` and due items in `review-queue.md`. Keep an unfinished task first. Use one main objective and up to two due items. Avoid hints or models that reveal an assessment answer.
4. Check relevant notebook entries before teaching a familiar topic. Use [grammar-lesson](../grammar-lesson/SKILL.md) for a rule, [workplace-practice](../workplace-practice/SKILL.md) for a work situation or [notebook-review](../notebook-review/SKILL.md) for recall. Use the course material directly for other tasks. Keep the selected teacher. Let each skill handle its own notebook operation.
5. Ask one question at a time. Wait for the reply. Answer side questions and return to the pending task. Use real audio for listening and pronunciation assessment. Leave those tasks open when only text is available.

## Record a checkpoint

Only this skill updates course records during a course session. A request to check progress is read-only. A prompt, a model or a day on the calendar does not count as learner performance.

1. After a learner attempt, record the date, medium, original attempt, support, retry and outcome in the designated lesson history. Link the notebook entry if relevant. Reuse the current lesson. Check for an existing record before creating one.
2. Update the relevant evidence in `learning-profile.md`. Distinguish independent use from a coached retry. Apply the learner's criteria for consolidation.
3. Use the [review result](../notebook-review/SKILL.md#course-review) and the queue rules to update the due item once. Keep unanswered items pending.
4. Update `progress.md` last. Link the lesson and leave one precise next action under **Next session**. Advance only when the curriculum criteria are met. Leave the syllabus unchanged unless the learner requests a revision.

For each change, read the latest file again. Preserve unrelated edits. Reconcile a newer attempt before writing. Stop if the records conflict. In local mode, use workspace file edits in the course folder. In Work, stage UTF-8 Markdown and replace the bytes of the existing Drive ID with MIME type `text/markdown`. Use a new ID only for a new record. Reopen each changed file and verify the content, location and identity. If a save fails, report what remains unsaved. Check completed steps before a retry.
