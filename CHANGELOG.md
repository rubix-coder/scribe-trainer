# Scribe pace trainer: changelog

Keep this next to scribe-pace-trainer.html. Newest first.

## Next (not built yet)
- Make Settings simpler and easier to understand.

## v9.8, 20 Dec 2026
- "Nothing heard for a while. Speaking?" showed while speaking (seen in Firefox). The warning (and, on the web link, a quiet restart of listening) came after 12 seconds with nothing from the speech service. Three things made it fire while someone was speaking:
  1. Firefox's on-device speech may send each sentence only when it ends, with nothing in between. A sentence longer than 12 seconds counted as silence, so the warning showed and, on the web link, listening was restarted in the middle of the sentence. Now, in a browser that sends no in-between words, speech is never called silence while the browser says someone is speaking, and the wait is 40 seconds. Chrome, which sends words as they are spoken, keeps the 12 seconds.
  2. Waiting for the writer counted as silence. After the speaker waited for the writer to catch up, the warning came up the moment the writer finished. Now the time counts only from when the writer has caught up (a paused writer or an open spelling box don't count either).
  3. In the offline file, the bar said "Press Restart listening" but no button showed. Now the Restart listening button appears there. (The GitHub Pages link is now the main way to use the page; there listening restarts by itself.)
- The warning goes away the moment any word or sound arrives, and on Stop.
- Misheard words such as "past" for "pace" come from the browser's speech recognition, not from this page.
- Checks: 238 unit (new: 40 s of Chrome-style speech and 72 s of Firefox-style speech, with words only every 18 seconds, never warn or restart, on the web link or the offline file; real silence still warns or restarts; words clear it at once; waiting for a slow writer does not warn), 41 end-to-end, 18 timer, 18 practice-page save, 48 tour and theme, 10 layout, 4 PDF. Also run in real headless Chrome 131 on a served page with a stand-in speech service in both styles: no warnings or restarts while speaking. The same Firefox-style run on version 9.7 showed the warning twice and restarted listening twice mid-sentence. Not tried in real Firefox or with a real microphone.

## v9.7, 20 Dec 2026
- How to tour, spelling step: it pointed at the empty page, because the spelling box only appears while speaking. Now that step shows a sample spelling box at the writer's cursor, with "scientific" as heard and the faint "Spell the word" hint. It goes away on the next step, Back, Skip tour or Escape. It is only a picture: no microphone, no speech, nothing written or saved, and it floats so nothing moves.
- Checked every step in real (headless) Chrome. Two more pointed at something hidden or crowded: "If listening stops" now shows a sample Restart listening bar at the bottom, and "Settings" folds the sections so all six names show, with the card beside the panel instead of over it. Sections open again as they were afterwards.
- Screenshots: six real Chrome screenshots of the tour (welcome, Start speaking, spelling box, notebooks, Settings, and the spelling box on a phone in dark), in docs/screenshots, shown in USER_GUIDE.md, guide.html, the PDF and the README.
- Checks: 221 unit, 41 end-to-end, 18 timer, 18 practice-page save, 48 tour and theme (new: sample spelling box shown and removed, sample bar, Settings sections restored, nothing saved), 10 layout, 4 PDF.

## v9.6, 20 Dec 2026
- How to tour: a "How to" button with a lightbulb in the top bar runs a 12-step tour. A highlight moves to each part (Start speaking, pace bar, the writer's page, spelling box, notebooks and Save page, PDF, exam timer, spoken commands, Restart listening, Settings) with one line about it, and Next, Back and Skip tour. Arrow keys move between steps; Escape ends it. It starts only when pressed (also from Help, "Take the tour"), never by itself. It does not use the microphone or speak, and it floats over the page, so nothing moves. Light, dark and phone width.
- Light theme by default for anyone who has not picked a theme. The Theme button goes Light, Dark, Auto. A theme already chosen is kept.
- User guide: USER_GUIDE.md for the repository (every feature, every Settings option, spoken commands, tips, privacy, troubleshooting), a printable guide.html, and a PDF of it. README has a Getting started section.
- Checks: 221 unit, 41 end-to-end (theme checks now start on Light), 18 timer, 18 practice-page save, 37 tour and theme (new), 10 layout, 4 PDF. Not tried in real Chrome.

## v9.5, 20 Dec 2026
- Saving the practice page. Before: making or opening a notebook while the practice page had words wiped those words, because the notebook opened an empty or older page. Now the words are never dropped. Making a notebook keeps them as its Page 1. Opening a notebook keeps them as a new page there. Tapping an older page first keeps them as a new page, then shows the page you tapped. The notebook list says where they went.
- A "Save page" button sits next to "Practice page (not saved)". It opens the same form (Subject, Section, Save). It hides once the page is in a notebook. New notebook with words on the practice page asks the same way.
- The fast example's words are not saved into a notebook.
- Help and the note at the bottom mention Save page.
- Checks: 221 unit, 40 end-to-end, 18 timer, 18 practice-page save (new; they fail on v9.4), 10 layout, 4 PDF. Not tried in real Chrome.

## v9.4, 20 Dec 2026
- Offline file (opened from Downloads): Chrome kept asking "This file wants to use your microphone" even after "Allow while visiting the site". Chrome does not keep the microphone permission for a page opened as a file, so it asks every time listening starts. Before, the page started listening again by itself after each pause, and also asked for the microphone separately, so the prompt came back again and again. Now, in the offline file, the page never starts listening by itself and never asks for the microphone separately. When Chrome stops listening after a pause, the page shows "Chrome stopped listening. Press Restart listening to carry on." Each Restart listening press asks once. From the web link, listening still carries on by itself until Stop.
- Exam timer box: it closes by itself when you press Start, when you click outside it, and on Escape.
- Checks: 221 unit (new: offline file starts once, never restarts by itself, never asks for the microphone separately, Restart asks once), 40 end-to-end, 18 timer (new: Start, click outside and Escape close the box), 10 layout, 4 PDF. Not tried in real Chrome.

## v9.3, 20 Dec 2026
- Start again in the spelling box: it cleared the letters, but nothing on screen changed, so it looked broken (in the screenshot there were no letters yet, because "sci" had been left out). Now it clears the letters and the box, says "Cleared. Say the letters again, one at a time, then done", keeps the box open, and makes sure listening is on.
- Letters heard run together: when the speech service hears "sci" instead of "S, C, I", it now counts as those letters when they fit the word (the start of "scientific", or a run of letters in it). Letter names still work ("see" is C, "double T" is TT). Short everyday words like "the", "and", "is" are still left out.
- "version 92 version 9.2": "92" and "9.2" were treated as the same word, because the dot was ignored when comparing the first guess with the final words. Now they differ, so when the speech service changes a number it is corrected on the page (if written in the last few words) instead of being kept. Whether "version" was said twice can't be told from the screenshot.
- Checks: 220 unit (new: "sci" as letters, Start again, "see" as C, 92 corrected to 9.2; the 92/9.2 check fails on v9.2), 40 end-to-end, 12 timer, 10 layout, 4 PDF. Not tried in real Chrome.

## v9.2, 20 Dec 2026
- Spelling "stopped asking": two causes. (1) The hard-word bar was tied to speed: at 60 words a minute only words of 14+ letters were asked, at 28 only 14+, at 20 only 12+; "estrange" (8 letters) was asked only at 8 words a minute or slower, and "chlorophyll", "neurobiology", "Transformers" never at 60. (2) A word spelled once is remembered and not asked again; "photosynthesis" was already in that list. Now: words of 6+ letters (8 or slower), 7+ (to 20), 8+ (to 35), 9+ (faster) are asked, except everyday words like "because", "children", "something"; subject words up to 35 words a minute; your own list always. "estrange": before, not asked above 8 words a minute; now asked up to 35. Settings shows, under the spelling choice, what counts as hard at the current speed and how many words are already remembered.
- Listening keeps going until Stop or Pause writer, in the offline file too. When Chrome ends listening (after a pause, "no-speech", "network" or "aborted"), it starts again by itself, waiting a little longer if it keeps ending (0, 0.4, then 2 seconds). If no sound or result comes for 12 seconds, it restarts the speech service (Chrome sometimes goes quiet without saying so). In the offline file, the page also holds the microphone open while listening, to help Chrome keep the permission. Choose "Allow while visiting the site" when Chrome asks; with "Allow this time" Chrome may ask on each restart.
- While a restart is not working, the bar says "Not listening" or "Nothing heard for a while", never "keeping up".
- Numbers: "nine point one", "9 point 1", "3 dot 14" and Chrome's own "9.1" are written as 9.1 and 3.14 (before, the dot was stripped or "point 1" became a list line). "point 1" right after a written number joins it. "point one" starts a numbered line only at the start of a phrase with no number before it.
- A bullet or number line with nothing on it is replaced by the next line instead of being left empty.
- Checks: 215 unit (new: decimals, numbered lines, empty bullet, spelling at 60/35/20 through the live path, hard-word note, offline restarts until Stop, quiet restart), 40 end-to-end, 12 timer, 10 layout, 4 PDF. Not tried in real Chrome; whether holding the microphone stops the offline prompt is untested.

## v9.1, 20 Dec 2026
- Simpler Settings, in six sections: This session, Writer and speed, Spelling, Calibrate for your writer, Notebooks and backup, Help and spoken commands.
- "Right now" and "How this round went" are merged into "This session": the round's numbers once (speaking speed, most behind, time in the green, words written), the writer speed line, microphone notes, Pause writer and Clear page, and "Type instead, or play an example". The live state text ("Listening", "keeping up") is no longer repeated in Settings; the main screen shows it.
- Spelling has its own section. The choices are short ("Yes, hard words", "Only my list", "Never") with the explanation as small text under them, so the list no longer runs past the drawer. No control in the drawer is wider than the drawer.
- The long list of spoken commands in Settings is replaced by a button that opens Help, where the full list is.
- Export as PDF: "Export this notebook as PDF" in the notebook list (for the open notebook), and "Export as PDF" under ⋯ for any notebook. The PDF is made on this device, with no upload and no internet: every page of the notebook, ruled lines and a red margin, the notebook name, page names and dates, and sheet numbers. A long page continues onto the next sheet. It uses a plain print font (Helvetica), not the handwriting font.
- Checks: 200 unit, 40 end-to-end, 12 timer, 10 layout (new: section order, short spelling choices, one set of numbers), 4 PDF (checked with real PDF tools: page count, every word, quotes, bullet and dash characters). Not tried in real Chrome.

## v9.0, 20 Dec 2026
- Listening that silently stops: the page now tracks whether the speech service is really running (its start, end and error events). If it stops while the microphone should be on, the page says "Not listening. Press Restart listening" in red (never "keeping up") and, in the web version, starts it again by itself within about 2 seconds. In the offline file opened from Downloads, Chrome asks for the microphone on every restart, so it shows the Restart listening button instead. Start, end and errors are logged in Chrome's console as [scribe] lines.
- Commands as Chrome mishears them: "double coats/codes" and "single coats/codes" work as quotes, "inverted comas" works, and "new live", "new lie" and "new lane" start a new line.
- The "!?" in the screenshot is how "exclamation mark question mark" is written; nothing else produces those two marks.
- Spelling waits: no more accepting after a pause and no 8-second carry-on. The writer waits for "done", Done, Enter, "skip" or Skip. Only single letters and "double X" count as letters; "start again" clears the letters and is never written; other words are left out, with a note in the box. Removed letter names that are ordinary words ("okay", "edge", "our").
- Fixing words later: tap or click a written word to change it in the same small box. Say "correct" and the word, at the start of a sentence, to change the last place it appears. Say "scratch that" to take back the last word. A corrected word also updates the remembered spelling.
- Checks: 200 unit (new: misheard quotes and new line, inverted comas, scratch that, correct a word, "correct" mid-sentence stays a word, Not listening and restart, spelling waits for done, "start again" never written), 40 end-to-end, 12 timer, 6 layout. Tap-to-change is not tested (the test browser cannot locate a click in text). Not tried in real Chrome.

## v8.9, 20 Dec 2026
- Spelling no longer stalls. Cause of the stop at "numerics": the writer waited for a spelling, and after v8.8 removed the voice nothing clear on screen said so. Also, the speech service's settled phrase (words already written) was taken as letters.
- A small box now opens at the writer's cursor: "Heard: “numerics”" above a box that says "Spell the word". Spoken letters fill the box as they come; typing works too. "done", a 1.5-second pause after the letters, Enter or Done writes the word as spelled (even if spelled wrongly). "skip", Skip, 8 seconds with no letters, or simply carrying on talking writes it as heard. The bar beside Start speaking shows "Waiting for a spelling: “numerics”, or say skip".
- Spelled words are remembered on this device (and in backups). Next time the writer writes the word without stopping, but more slowly the next 3 times: 2x, then 1.5x, then 1.25x the normal time for a word, then normal. Settings lists them under "Words already spelled", with Remove and "Forget all spelled words".
- "bullet one" (and "bullet point one") gives a bullet, not "• one".
- The microphone message no longer moves the page: it floats at the bottom with a "Restart listening" button (one click stops what is left and starts again). Start speaking also restarts it.
- The pace message area has a fixed height; long messages stay on one line (cut with …), and the top row no longer wraps on wide windows, so "keeping up", "slow down" and spelling messages don't shift the notebook.
- Checks: 190 unit, 40 end-to-end, 12 timer, 6 layout (jsdom: checks the message floats and the status area has a fixed size; real pixel positions not measured). Not tried in real Chrome.

## v8.8, 20 Dec 2026
- No computer voice while the microphone is on. In real Chrome, the writer's spoken "slow down" line cut into the microphone, and listening only came back after a long gap. Now the writer never speaks during dictation, and the spelling question shows on screen too.
- The warning moved to the bar beside Start speaking: green "The writer is keeping up"; orange "Slow down, the writer is behind by N words" (6 to 10 words); red "Stop and wait, the writer is behind by N words" (over 10); back to green once it catches up. The message takes the bar's colour.
- If the microphone ever does hear the writer's own line, only those words are skipped; the speaker's words right after it are kept (before, the rest of that phrase was dropped).
- "Speak the writer's reminders aloud" is off by default and only works when typing.
- Checks: 177 unit, 40 end-to-end, 12 timer. New: nothing spoken with the mic on, red warning with the gap, 3 more sentences all written, listening stays on. Not tried in real Chrome.

## v8.7, 20 Dec 2026
- Real-time writer: the writer starts on words as soon as they are heard, instead of waiting for the speech service to settle the whole phrase. Every heard word but the last counts as settled; the last one once it has stayed the same for 0.4 s. Then the writer keeps to the set speed, and anything said faster waits in line with the pace bar showing the gap.
- When the settled phrase arrives, only new words are added. If the service changed a word the writer has not written yet (for example "for" to "four"), the writer uses the corrected word. A word already written stays, like a real writer who has moved on.
- Spoken commands still work live: words that start a command ("full", "open", "point", "new", "question"...) wait for the rest, so "full stop" or "comma" is never written out as words first. "Point one", "bullet" and a bare "quote" count as commands only at the start of a phrase.
- Checks: 172 unit (new: starts before the phrase settles, no doubles, middle word corrected, last word waits, commands mid-stream, "number one" mid-phrase; still 51 of 51 words with restarts), 40 end-to-end, 12 timer. Not tried in real Chrome.

## v8.6, 20 Dec 2026
- Exam timer in the top row. Quick picks 5 min, 30 min, 1 h, 2 h, 3 h, or type hours and minutes (1 minute to 5 hours) and press Set. Start, Pause/Resume, Reset, Hide (Esc also hides it).
- The top button shows the time left ("2 h 41 min left", or "4:12 left" under an hour); the box shows it large (2:41:05). It runs on its own clock, separate from Start speaking and the writer, and keeps time while the page is in the background.
- Quiet alerts, no sound: orange with a note at 30 minutes left, red at 10 minutes (half and a sixth of the time for timers shorter than an hour), then "Time is up. Finish the sentence and stop."
- The chosen length is remembered on this device only.
- Fixed: a saved custom speed above 45 was dropped on reload (left over from raising the limit to 60 in v8.4).
- Help lists the timer. Checks: 165 unit, 40 end-to-end, 12 timer checks pass. Not tried in real Chrome.

## v8.5, 20 Dec 2026
- Lost words fixed. Cause: when the writer's coach spoke ("a little slower, please"), everything heard in the next few seconds was thrown away to avoid hearing the coach's own voice. So after the first sentence, later sentences lost most of their words. Now a phrase is dropped only when it clearly is the coach's own line.
- Words the speech service shows but never settles are kept: if it goes quiet for about 2 seconds, restarts, or stops, those words are written, and the settled text later skips what is already written. Tested with a 6-sentence stream with restarts and late results: 51 of 51 words written, none twice.
- "new line" works: it used to be trimmed away when it ended what was said.
- Spoken marks: full stop, period (at the end only), comma, question mark, exclamation mark, colon, semicolon, hyphen, dash, apostrophe, open/close bracket, open/close quote, quote ... unquote, end quote, inverted commas, quotation marks, open/close single quote. The speech service's own punctuation is ignored, so nothing is doubled.
- Layout: "new line"/"next line", "new paragraph"; at the start of a sentence "point one"/"number one" (to twenty) gives a new line starting 1., "bullet"/"bullet point" gives •, "section one" writes Section 1 on its own line, "heading" starts a new line. In the middle of a sentence these stay ordinary words.
- Help: a ? button in the top row lists the features and every spoken command, including the spelling commands (letters, "double T", "done", "start again", "skip").
- The pace bar and its message now sit beside Start speaking at the top of the page.
- Neutral wording: no he, him or his anywhere on the page ("Hearing you", "the speaker").
- Checks: 165 unit checks and 40 end-to-end checks pass. Not tried in real Chrome.

### Spoken commands (same list as in Help)
- Punctuation: "full stop" . | "period" . (at the end) | "comma" , | "question mark" ? | "exclamation mark" ! | "colon" : | "semicolon" ; | "hyphen" - | "dash" – | "apostrophe" ’
- Brackets: "open bracket" ( | "close bracket" )
- Quotes: "open quote" “ | "close quote" ” | "quote ... unquote" | "end quote" | "inverted commas" | "quotation marks" | "open single quote" ‘ | "close single quote" ’
- Layout: "new line" / "next line" | "new paragraph" | "point one" / "number one" (to twenty) | "bullet" / "bullet point" | "section one" | "heading" (these four at the start of a sentence)
- Spelling: say letters one at a time ("double T" for TT), "done" / "finished" / "that's it", "start again", "skip"

## v8.4, 20 Dec 2026
- Spelling, Done: the writer starts again the moment Done is pressed (measured: first letter 2 ms after Done). The wait he saw comes from the speech service, which only sends his words once he pauses; the page now says so honestly instead of looking stuck: "Hearing him. His words reach the writer when the speech service finishes them..." and the state reads "Listening, catching his words" or "Listening, writer waiting for words".
- Spelling by voice: words he says after "done" in the same breath are now written (before, they were thrown away). Letters or "done" that the speech service delivers a few seconds after Done is pressed are no longer written onto the page.
- Custom speed now goes up to 60 words a minute (was 45). Presets unchanged.
- Pace check: the speed counts whole words, not characters. Measured over 60 s: set 33 gives 33 whole words (about 203 letters and spaces), with or without pauses; set 60 gives 60. 33 words a minute is one word every 1.8 seconds, so it will feel slow next to normal talking (about 110 to 150 words a minute). There is no letter animation slowing it; only the blinking cursor.
- Checks: 153 unit checks and 40 end-to-end checks pass. Not tried in real Chrome or with real speech.

## v8.3, 20 Dec 2026
- Rename is now plain text boxes right on the row (no more box that looked like a dropdown at the bottom). Enter saves, Esc cancels. A page's rename box starts empty with "A name, like Clouds"; leaving it empty keeps "Page N".
- The ⋯ actions open in a small indented box under their own row, so they no longer look like part of the next row.
- Messages now show next to the button that caused them: backup, import and Delete all notebooks in the backup section; deleting a writer profile next to the profiles. Before, they went into the closed notebook list where nobody saw them.
- Only one Clear page button (under Right now). The second one in the writer section is gone; the speed hint now points to it.
- Undo clear sits beside Start speaking instead of floating over the writing.
- Wording: "This page is empty and ready. Everything he says on it is saved as he goes." (was "New page. What he says..."); "like a real writer" (was "like a real child"); backup messages say pages, not answers; section box shows "General" as its example; top button reads "Download".
- Even sizes: all top-row buttons 36 px tall, the gear the same size, notebook-list buttons 40 px. Gear uses the text colour so it shows in dark theme.
- Narrow windows: the top buttons wrap under the title instead of pushing the gear off the edge; long notebook names wrap.
- Keyboard focus ring also shows on the Settings section headings.
- Checks: 149 unit checks and 40 end-to-end checks (jsdom) pass. Not tried in real Chrome or with real sound.

## v8.2, 20 Dec 2026
- Notebooks are one simple list, named Subject · Section (for example "Science · General"). Tap one to write in it: its latest page opens, or Page 1 dated today if it is new. The open notebook's pages sit under it, with one New page button. One New notebook button (pick or type a subject, then a section). Rename, Move, Close and Delete are behind a small ⋯ on each row. An empty page made just by opening a notebook is not kept.
- The page header shows the open notebook and page, for example "Science · General · Page 1", and the date.
- Notebook backup and delete-all moved into Settings.
- Theme button in the top row: Auto, Light, Dark (remembered in this browser).
- Download offline copy button in the top row (inside claude.ai only; the offline file is already the copy).

## v8, 20 Dec 2026
- Notebooks on the page: press the notebook name at the top of the page to open the notebook panel. It lists the pages of a section (Page 1, Page 2, with date and word count) with Open; the open page has Close, Rename, Delete and Move (to any subject and section). Browsing subjects in the panel no longer closes the open page. Moved out of Settings.
- The page header always shows the open notebook as Subject › Section › Page name, with its page number and the date it was started.
- Computer voice: inside claude.ai the writer test and the reminders now use Claude's own voice; the offline copy uses Chrome's voice. If no sound starts within 4 seconds, the page says so and switches the writer test to "copy a passage from the screen for one minute".
- Writer speeds from published research. Class 1 to 9 use average copying speeds by grade from Graham, Berninger, Weintraub and Schafer (1998), as tabled by Montgomery County Public Schools: 4, 7, 10, 13, 15, 17, 20, 23, 24 words a minute. That study stops at grade 9, so Class 10 to 12 (25, 26, 28) continue its trend and stay within Hedderly (1995) UK sentence-completion averages for ages 15 to 18 (17, 20, 23, 25; top 10%: 21, 25, 27, 28).
  Old: Class 1 4, 2 6, 3 8, 4 10, 5 13, 6 16, 7 18, 8 20, 9 22, 10 24, 11 26, 12 28. New: Class 1 4, 2 7, 3 10, 4 13, 5 15, 6 17, 7 20, 8 23, 9 24, 10 25, 11 26, 12 28.
- Adult presets (thin data, rough): 18 to 25 about 25 (Hedderly's age-18 average), 26 to 40 about 20 (Hedderly's adult average), over 40 about 15 (no good source; one cited adult figure for ages 18 to 64 is about 13 words a minute copying).
- Optional line under the page showing set versus actual writer speed (Settings > Writer speed and class).
- Writer profiles: save a writer's name, age, speed, pauses and spelling settings; pick, update or delete them later. Kept in this browser and in the backup file.

## v7.1, 20 Dec 2026
- Fix: a broken style block in v7 made the notebook narrow and showed Settings as a plain page under it. The notebook now fills the window width and Settings opens as a side panel, closed until you press the gear.
- Fix: the "Download offline copy" button no longer shows when it isn't needed.
- Added a style check to the tests (csscheck.py) so a broken style block can't ship again.

## v7, 20 Dec 2026
- Quieter page: a small Start speaking button on the notebook's right edge, in the same plain style as the other buttons, with a small light that turns red while listening.
- Top cut to one short row: the title and a Settings button. Word counts, writer speed readout, hints, Pause writer and Clear page moved into Settings > Right now.
- Each page shows its subject and section, and in a notebook the answer's name, page number and the date it was started.
- Class 1 writer added (about 4 words a minute).
- If the microphone has a problem, one short line appears at the top with "See why".

## v6, 20 Dec 2026
- The writer stops at hard words and asks him to spell them out loud or by typing. Hard words follow the writer's class, plus a Science, Social Studies and Civics list, plus your own words. Can be switched off.
- Clearer message when live speech isn't available (on claude.ai it only works for the account that made the page).

## v5, 20 Dec 2026
- The writer keeps exactly to the set speed (before, pauses at commas and full stops made it about 13% slow). Settings show set speed versus actual average.
- Plain, same-size buttons.
- Opened as a file, the page no longer restarts listening by itself, so Chrome doesn't ask for the microphone in the middle of an answer.

## v4, 20 Dec 2026
- Start and Stop button with a state light and live word counts; plain messages when the microphone is blocked, busy or not available.
- Calm layout with a Settings panel.
- Notebooks: Science, Social Studies, Civics and Arts, with sections and saved answers you can reopen and continue; export, import and delete. Saved only in that browser on that laptop.

## v3, 20 Dec 2026
- Class 2 to Class 12 presets, a live speed box, Pause and Resume writer, Clear page.
- Optional calibration: his speaking speed and the real writer's speed, with "Skip, use defaults".
- (v2 was folded into v3 and never released on its own.)

## v1, 20 Dec 2026
- First practice mock: speak, a pretend writer copies at a chosen class speed, a pace bar and spoken reminders, and an offline copy.
