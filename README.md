# Kiro AI

A palm reading web app. You upload photos of both palms, watch the image processing happen step by step, and get a reading you can ask questions about, in English, Sinhala or Tamil.

> **Team project**, built for the Digital Image Processing coursework at NIBM.

Palmistry is an old art, not a science. The app says so to its users, and the project makes no accuracy claim about its readings.

## How it works

1. **Check the photos.** File type, size, focus, light, and whether a palm is in view.
2. **Find the hand.** MediaPipe locates 21 points on each hand.
3. **Process the image.** OpenCV makes six pictures that the user can compare: grayscale, Gaussian blur, CLAHE, Canny edges, threshold and morphology.
4. **Trace the lines.** The palm is straightened, then a ridge map and Viterbi path tracing look for the heart, head, life, fate and sun lines. Each one is marked detected, uncertain or not visible.
5. **Look up the meaning.** The findings are matched to a 68-entry knowledge base.
6. **Write the reading.** Gemini writes the text from those entries, and rules check every passage. Gemini receives the findings as words, never the photo. If a passage fails the checks, fixed wording is used.

A profile can also be locked with a palm. This uses classical image processing (a crease map and Gabor codes), and stores an encrypted template, not a photo.

## Built with

| Part | Tools |
| --- | --- |
| Computer vision | Python, OpenCV, NumPy, MediaPipe |
| Language | Google Gemini, keyword retrieval (BM25) over a small knowledge base |
| Server | FastAPI, optional Cloud Firestore |
| Website | React, TypeScript, Vite, Tailwind CSS, three.js, GSAP |

## Run it

To see the website with sample data, you need Node.js 20.19 or newer:

```bash
npm install
npm run dev
```

To run the real server on Windows, you need Python 3.12 or newer and Node.js. Double-click `run.bat`, and it sets up the rest. To have Gemini write the readings, put your own key in `backend/.env` (see [`backend/.env.example`](backend/.env.example)). No keys are included here.

## Known limits

- The line finder was tuned on a small number of real photos and many drawn hands.
- The knowledge base was drafted with an AI, and a person has not yet checked it against its sources.
- A native speaker has not yet checked the Sinhala and Tamil text.

## Credits

- **AI assistance:** Claude, by Anthropic, wrote much of the code, including the server, the tests and the documents. The details are in the [project guide](docs/PROJECT_GUIDE.md#help-from-an-ai).
- **Libraries, licences and palmistry sources:** listed in the [project guide](docs/PROJECT_GUIDE.md#acknowledgements).
- The sample hands in this repository are drawings. No photo of a real person is included.

## Read more

- [Project guide](docs/PROJECT_GUIDE.md)
- [Backend](backend/README.md)
- [How the language model is used](docs/LLM_DESIGN.md)
- [API contract](docs/API_CONTRACT.md)
