# Readback

Readback follows a screen shared in a video meeting and reads it to blind and low-vision participants. A shared screen reaches the other participants as video, so a screen reader finds no text in it. Gemini Nano in Chrome announces each new screen on the device within a few seconds, and Gemini in the cloud turns tables, charts, and diagrams into tables and lists a screen reader can navigate. Both run through Firebase AI Logic hybrid inference.

- App: https://readback-meet.web.app (Chrome 139 or later on a desktop computer)
- Built for #BuildHybridAI 2026

## What it does

1. Open Readback in Chrome next to your meeting, or in the meeting tab's side panel using the Chrome extension. Press "Follow a shared screen" and choose the meeting tab or window. "Play the sample meeting" runs an eight-slide presentation through the same capture path, so you can try it without a call.
2. Readback checks the shared video feed a few times a second using plain pixel comparison without calling a model. It ignores regions that never stop moving, such as a camera tile, and it does not react when the presenter only moves the pointer.
3. Readback keeps keyboard focus on its own tab when sharing starts, so your screen reader stays where the announcements are. When the screen changes and settles, Gemini Nano reads the frame in Chrome and Readback announces its title and content type: "Screen 3. Revenue by region, in millions of dollars. Table." The announcement goes to an ARIA live region so your screen reader speaks it, or Readback can speak it aloud itself. On text screens, Gemini Nano also reads the body lines on the device.
4. When Gemini Nano identifies a screen as a table, chart, or diagram, Readback sends that single frame to Gemini in the cloud. The cloud model returns a one-sentence summary and structured content: an HTML table with row and column headers that screen reader users can navigate cell by cell, chart values (including values read from the axis when a chart is unlabeled), or the steps of a diagram such as a flowchart following its arrows. With "Keep tables on this device" turned on, Gemini Nano builds the table and that frame is not uploaded.
5. You can type a question about the current screen at any time, such as "Which region grew the most?" or "What changed from the previous slide?" When online, Gemini in the cloud answers using the current and previous frames along with the text and tables Readback has collected from earlier screens, so you can also ask about a slide from several screens back. When offline, Readback falls back to Gemini Nano on the current frame and notes that the on-device model answered.
6. Every screen stays in a list under headings, with its text and data, so you can go back while the presenter moves on. Alt+P pauses spoken announcements when someone is talking, though new screens are still transcribed and added to the list. Alt+R reads the current screen again, and Escape stops the voice. In the side panel, Alt+Shift+P and Alt+Shift+R work the same way while focus stays in the meeting, and Alt+Shift+Q jumps to the question box. The side panel keeps tables on the device by default, and if a cloud request has not answered within twelve seconds, Gemini Nano answers instead.
7. When the meeting ends, Readback writes a short summary and exports everything that was shown as one HTML file with headings, lists, and tables.

Each item on screen carries an "On device" or "Cloud" badge based on `response.inferenceSource`, and a counter shows how many reads ran on the device and how many megabytes of frames were never uploaded.

## Where Firebase AI Logic is used

Every model call goes through the Firebase AI Logic Web SDK (`firebase/ai`). App Check with reCAPTCHA Enterprise is enforced on the Firebase AI Logic API.

| Step | Firebase AI Logic call | Why it runs there |
|---|---|---|
| Announce each new screen: title and kind of content | `InferenceMode.ONLY_ON_DEVICE`, image input, `onDeviceParams.promptOptions.responseConstraint` | It runs on every screen change for the whole meeting. Routine screens stay on the device, and announcements do not depend on the connection or compete with the call for upload bandwidth: on a throttled link, on-device medians were 1.7 and 3.1 seconds across two runs (the slower one recorded while other workloads were running on the same machine), versus 3.5 seconds in the cloud. |
| Read the body lines of a text screen | `InferenceMode.ONLY_ON_DEVICE`, image input, `onDeviceParams.promptOptions.responseConstraint` | Runs on the device so body text is ready within seconds without uploading frames. |
| Decide whether a screen needs the cloud | The `kind` field of the on-device answer | Only tables, charts, and diagrams go to the cloud. In the sample meeting, that is 5 of 8 screens. |
| Turn a table, chart, or diagram into data | `InferenceMode.ONLY_IN_CLOUD` on `gemini-4-hydrogen`, the larger of the two cloud models the app uses, with `responseSchema` and `thinkingConfig` | On our test set, the on-device model answered 45 and 53 of 91 questions about dense tables, unlabeled charts, and flowcharts in two runs, while this model answered 90 and 91. |
| Answer a question about the screen | `InferenceMode.PREFER_IN_CLOUD` with `generateContentStream()` (current and previous frames plus the text and tables collected from earlier screens when online; current frame offline) | Answering across recent frames and earlier slides needs the cloud model's larger context and visual reasoning; `PREFER_IN_CLOUD` falls back to Gemini Nano on the current frame when offline. |
| Read a screen when the on-device model stalls | The same schema sent with `InferenceMode.ONLY_IN_CLOUD` on `gemini-3.5-flash-lite` | If Gemini Nano gives no answer in eight seconds, that one screen is read in the cloud, so an announcement always arrives. |
| Build a table without uploading the frame | `InferenceMode.ONLY_ON_DEVICE` with the same JSON schema as the cloud `responseSchema` passed as `responseConstraint` | Runs when "Keep tables on this device" is on (keeping table figures on the device) or when the app is offline. Readback aligns headers and cells if Gemini Nano includes row labels in the header list or omits a blank corner header, and keeps the table only if it passes the row-and-column check (one cell per column header in every row); otherwise it falls back to reading plain lines on the device. |
| Read a chart or diagram offline, or an on-device table that fails validation | `InferenceMode.ONLY_ON_DEVICE` (same plain-text call used for slide body text) | When the cloud cannot be reached for a chart or diagram, or when an on-device table fails the row-and-column check, Gemini Nano reads the visible text on the device as plain lines and Readback notes that table or step structure is unavailable. |
| Write the meeting summary | `InferenceMode.ONLY_IN_CLOUD`, text only | It summarizes the text already collected during the meeting without sending any images. |

The on-device call and the cloud fallback share one JSON schema: the cloud takes it as `responseSchema` and Gemini Nano as `responseConstraint`. In a browser without Gemini Nano, Readback asks for consent and then reads each screen with the cloud model through the same schema. With "Describe tables, charts, and diagrams automatically in the cloud" turned off, no frame leaves the device unless you ask a question.

`src/watch.js` runs the change detection. It compares a 192 by 108 grayscale copy of each sample with the previous sample and with the last reported screen, waits for two quiet samples in a row, and excludes pixels that changed in most of the recent samples. When more than 30% of the frame changes, Readback announces a new screen; a smaller change is announced as an addition to the current screen, so a bullet revealed on click is read as "Added:".

The reader and line prompts tell the model to leave out the meeting app's own text, such as participant names, "is presenting" labels, and clocks.

The app is plain JavaScript with Vite, hosted on Firebase Hosting. The Chrome extension loads the same hosted app in Chrome's side panel and forwards keyboard shortcuts to it, so every model call still goes through the same Firebase project and App Check.

## Results on the test set

We built 86 test slides at 1280 by 720 with JPEG compression similar to a shared screen: 50 everyday slides (bullet lists, tables, bar charts, section titles) and 36 hard ones (12-row tables with 8 columns, bar charts with no printed values, three-series line charts, and flowcharts whose boxes are placed out of order). `eval/follow.html` plays them as a meeting, with a camera tile that keeps moving and a pointer that moves once per slide, and runs the app's own watcher and reader on the stream.

| Following 86 screens | Gemini Nano on the device (four runs) | Same app with `gemini-3.5-flash-lite` in the cloud reading every screen (two runs) |
|---|---|---|
| Screens announced | 86 of 86 in each run | 86 of 86 in each run |
| Content type right (text, table, chart, or diagram) | 85, 86, 86, 86 of 86 | 86, 86 of 86 |
| Announcements with no new screen | 0, 0, 0, 0 | 0, 0 |
| Title read exactly | 83, 84, 83, 84 of 86 | 86, 86 of 86 |
| Time from the screen appearing to the announcement, median | 2.6 s, 1.6 s, 1.6 s, 2.8 s | 2.7 s, 2.7 s |
| Frames uploaded | 0 | 86 (3.3 MB) |

About one second of the time to announcement is spent waiting for the frame to settle, and the rest is model inference. Gemini Nano's inference took a median of 0.6 seconds in two runs and 1.7 to 1.8 seconds in the other two (including a fourth run recorded while other workloads were running on the same machine), keeping total announcement time close to the cloud's 2.7-second median even under local load. The titles Gemini Nano missed in the first run were two section slides where it included the subtitle and one where it changed "Fulfilment" to "Fulfillment".

| First 30 screens on a throttled connection (600 kbit/s up, 1.5 Mbit/s down, 300 ms delay) | Gemini Nano on the device (two runs) | `gemini-3.5-flash-lite` in the cloud reading every screen |
|---|---|---|
| Screens announced | 30 of 30, 30 of 30 | 30 of 30 |
| Time to the announcement, median | 1.7 s, 3.1 s | 3.5 s |
| Time to the announcement, 90th percentile | 2.4 s, 3.6 s | 4.1 s |

The 3.1-second on-device median was recorded under the same local load as the fourth run above.

We also captured 43 real web screens at 1280 by 720 and played them the same way: 10 Wikipedia tables, 9 source files and 8 CSV files on GitHub, 8 MDN articles, and 8 Our World in Data charts. `tools/capture-real.mjs` saves each page with an answer key taken from its own DOM.

| Following 43 real web screens | Gemini Nano on the device (two runs) | `gemini-3.5-flash-lite` in the cloud reading every screen |
|---|---|---|
| Screens announced | 43 of 43, 43 of 43 | 43 of 43 |
| Announcements with no new screen | 0, 0 | 0 |
| Announced title names the page heading, the table caption, or the file on screen | 40, 39 of 43 | 35 of 43 |
| Content type right (a CSV shown as raw text counts as table or code) | 42, 42 of 43 | 42 of 43 |
| Time from the screen appearing to the announcement, median | 2.9 s, 3.0 s | 2.8 s |
| Frames uploaded | 0 | 43 (4.9 MB) |

On 14 single-cell questions about seven of the Wikipedia tables, Gemini Nano answered 10, while both cloud models matched 13 exactly and included the cell's footnote marker on the fourteenth.

| 91 questions about the 36 hard slides (two runs) | Gemini Nano | `gemini-3.5-flash-lite` | `gemini-4-hydrogen` |
|---|---|---|---|
| One cell of a 12 by 8 table (10) | 7, 7 | 10, 10 | 10, 10 |
| Which row is highest in a column (10) | 2, 3 | 9, 10 | 10, 10 |
| Sum of one row (10) | 0, 0 | 3, 3 | 10, 10 |
| Value of a bar read from the axis, within 8% of the scale (10) | 7, 8 | 10, 10 | 10, 10 |
| Tallest bar (10) | 10, 9 | 10, 10 | 10, 10 |
| Second tallest bar (10) | 4, 6 | 10, 10 | 10, 10 |
| Which line rose the most; which line is highest in a month (19) | 9, 12 | 15, 15 | 18, 19 |
| Next step and last step of a flowchart (12) | 6, 8 | 10, 10 | 12, 12 |
| Total (91) | 45, 53 | 77, 78 | 90, 91 |

These results show why Readback splits the work between models. Gemini Nano reads titles and plain text quickly and accurately; on the 12 clean four-by-four tables in the everyday set, it also answered 36 of 36 single-cell questions. Accuracy drops when a question requires combining many cells, estimating from an axis, or following arrows, so Readback sends those screens to the cloud.

For the data descriptions themselves, `eval/detail.html` runs the app's cloud description on the 22 table and chart slides in the everyday set against their ground-truth values: 217 of 217 printed values matched ground truth, 25 of 25 values read from an axis were within 8% of the axis range, and median latency was 5.5 seconds. Passing `?where=device` runs Gemini Nano on the same slides. In two runs on the 12 table slides, 11 and 12 tables passed the app's row-and-column check (one table in the first run timed out at 15 seconds); every printed value matched ground truth across those 23 tables, with median times of 4.8 and 5.0 seconds. Across the same two runs on the 10 chart slides, Gemini Nano matched all ground-truth values within that 8% axis tolerance on 3 and 3 slides, respectively, so charts stay in the cloud.

All timings are from an Apple M5 Max test machine. `eval/out/` has the per-slide results of each run.

## Run it locally

Create a Firebase project with Firebase AI Logic (Gemini Developer API) and App Check with reCAPTCHA Enterprise, then:

```
cp firebase-config.example.json firebase-config.json   # paste your web app config
echo "VITE_RECAPTCHA_SITE_KEY=<your site key>" > .env.production
echo "VITE_APPCHECK_DEBUG_TOKEN=<a debug token registered in App Check>" > .env.development.local
npm install
npm run dev        # http://localhost:5184
```

To reproduce the measurements, start Chrome with `--remote-debugging-port=9333`, open the app once so the on-device model is downloaded, and run:

```
node eval/run.mjs "follow.html" follow-device          # following 86 screens on the device
node eval/run.mjs "follow.html?where=cloud" follow-cloud # the same with the cloud model reading every screen
node eval/run.mjs "detail.html" detail                   # cloud data descriptions on 22 table and chart slides
node eval/run.mjs "detail.html?where=device" detail-device # the same slides with Gemini Nano building the data
node eval/run.mjs "questions.html" questions             # 91 questions, on-device model against two cloud models
node eval/run.mjs "follow.html?set=real" follow-real      # following the 43 real web screens
node eval/run.mjs "follow.html?n=30" follow-slow slow     # first 30 screens on a throttled connection
```

The test slides are in `public/eval/` with their answer key in `public/eval/slides.json`. The real web screens are in `public/eval/real/`; they are screenshots of public pages from Wikipedia, GitHub, MDN, and Our World in Data, kept under each source's own license, and `real.json` lists the address of every page. The sample presentation in `public/sample/` is made by `tools/make-sample.mjs`; the company and every number in it are invented.

## Side panel extension

`extension/` is a Chrome extension that opens Readback in the side panel of the current tab and passes Alt+Shift+P, Alt+Shift+R, and Alt+Shift+Q to it. Load it in chrome://extensions with Developer mode on ("Load unpacked"). It shows the hosted app at https://readback-meet.web.app; add `?app=http://localhost:5184/` to `panel.html` to point it at a local server.

## License

Apache 2.0
