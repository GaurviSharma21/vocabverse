# VOCABVERSE v3

Run with VS Code Live Server. The app uses local IndexedDB for learning records.

## Lesson flow
- The first 10 prepared words are shown together with English and Hindi meanings, synonyms, antonyms and two example sentences each.
- Start the quiz only after studying all 10. Each answer is checked immediately with correct/incorrect feedback.
- At the end, score is calculated. Each correct word is marked mastered and scheduled for next-day revision; each incorrect word enters the revision queue.
- Revision displays the due word cards and then runs a quiz. A passed revision is scheduled for the following day.
- Dashboard tracks average score, best score, mastered words, revision queue and practice streak.

## Vocabulary meaning policy
The 2,000-word library is restricted to unique English vocabulary terms found in the supplied PDFs. The source PDFs do not provide an independent Hindi/English definition for every synonym and antonym. Such entries are marked `Meaning enrichment pending` rather than assigning a guessed meaning. The first 10 lesson-ready entries have complete study cards. To complete the remaining library, enrich each term with an English definition, Hindi meaning, 1–2 examples, and a quiz; keep the vocabulary term list PDF-only and label any dictionary-derived definitions with their dictionary source.

## Progress safety
Stable word IDs are used. Word imports are additive and never overwrite existing learning progress. Export backups from My Progress before clearing browser data or moving devices.
\n## Today's words\nThe dedicated Today's words navigation page always displays the full current 10-word lesson again, including meanings, Hindi meanings, synonyms, antonyms and examples. Reviewing these cards does not modify quiz results, mastery or revision status. A quiz retake is available separately.\n
## Daily batch progression (v5)
The app saves the active lesson date and batch index in IndexedDB. On the next calendar day it advances to the next batch of ten lesson-ready headwords exactly once, even if the page is refreshed multiple times. The Day 2 batch is populated with the next ten PDF headwords that have source Hindi meanings and individual study cards. Existing Day 1 mastery records are retained. The revision queue checks all lesson-ready batches, not just the currently displayed ten. The sidebar mastery bar is measured against the full vocabulary-library target rather than resetting to the current day's batch.

## VOCABVERSE v6 features
- Smart spaced revision: successful recall schedules the next review at 1, 3, 7, 15 and 30 days; an incorrect answer returns the word to the revision queue for the next day.
- Mistake notebook: incorrect quiz answers are saved with the question, selected answer, correct answer, format and repeat count. A later correct recall clears the saved mistake.
- Multiple quiz formats: meaning, synonym, antonym, fill-in-the-blank and contextual usage questions rotate through daily and revision quizzes, with immediate feedback.
- Mock exam mode: 10, 20 or 30 timed questions (one minute per question), drawn from lesson-ready words. Mock scores are stored separately and do not overwrite daily lesson mastery.
- Pronunciation: use the speaker button on a word card. Playback uses the browser's built-in speech synthesis; available voices depend on the device/browser and may require internet.
- Detailed analytics: mastery, quiz attempts, average score, mistakes by question type, recent quiz history and revision activity.
- Database upgrade: IndexedDB schema version 4 adds a mistakes store while preserving existing word IDs, progress, review history and quiz attempts.

## VOCABVERSE v7 corrections
- Answer choices are shuffled independently for every question, so the correct answer is not always option A.
- Mock timing is 40 seconds per question: 10 questions = 6m 40s, 20 = 13m 20s, 30 = 20m. The 30-question mock requires at least 30 lesson-ready cards; currently the bundled enriched lesson set contains 20 cards, so expand lesson-ready content before using that length.
- Revision Room holds words studied during the previous seven days and spaced-review items due today. A word is removed from the day's queue after it has been revised today. Incorrectly answered words are kept separately in Mistake notebook.
- Mistake notebook now has a dedicated practice button. It presents only missed words; a correct answer in that learning/revision practice clears the saved mistake.
- Learn new words is the guided current lesson and quiz. Today's words is a read-only reference copy of the current lesson.
- Analytics calculates attempted and correct totals per question format from newly stored question-level quiz records. Older attempts from v6 do not contain question-level answers, so they remain in overall quiz history but cannot be reconstructed into format-level statistics.
- My Progress lists all 20 currently bundled lesson cards rather than labelling them as the first 10.
