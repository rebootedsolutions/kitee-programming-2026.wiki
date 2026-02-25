# PRD: Project "Heirloom" (AI-Powered Genealogy Search)
**Owner/Developer:** You (Hobby Project)
**Target Workflow:** Automated download from Narc.fi / Digihakemisto ➔ AI Processing ➔ Fuzzy Search ➔ Manual Verification.

## 1. Core User Flow (The Happy Path)
1. You run a script that downloads 50 high-res images from *Kansallisarkisto* or *Digihakemisto*.
2. You point the "Heirloom" app to the local folder containing these images.
3. The app uploads them to a Vision AI (e.g., GPT-4o or Claude 3.5 Sonnet).
4. The AI returns a JSON object for each image containing: the Swedish transcription, the Finnish translation, and key extracted entities (Names, Dates, Villages).
5. You type "Johan Andersson 1745" into the search bar.
6. The UI returns a list of matching images, ranked by a **Match Score (e.g., 85%)**.
7. You click the top result. The screen splits: Left side shows the zoomable original image; Right side shows the Swedish text and Finnish translation. You verify the data.

---

## 2. Functional Requirements (The Logic)

### A. Data Ingestion & Storage
*   **Input:** System must accept a local directory path or allow drag-and-drop of 50+ images (`.jpg`, `.png`).
*   **Database:** Since the scale is small (max ~600 files per archive), a lightweight local database like **SQLite** is perfect. You don't need a massive cloud database.

### B. AI Processing Pipeline (The Brains)
When a batch is processed, the system will send the image to the Vision API with a strict system prompt.
*   **Requirement:** The API must return structured data (JSON) so it can be saved in the database.
*   **Data Fields Needed per Image:**
    *   `Raw_Transcription_SV`: The Old Swedish text exactly as written.
    *   `Translation_FI`: The Finnish translation of the text.
    *   `Extracted_Names`: Array of names found (e.g., ["Joh. Anders.", "Catharina"]).
    *   `Extracted_Years`: Array of years/dates found.
    *   `Extracted_Locations`: Array of villages/farms found.

### C. Fuzzy Search & Match Scoring Algorithm
Because of variations in spelling ("Matti" vs "Matts") and illegible characters, strict search will fail.
*   **Logic:** The search engine must use a string-matching algorithm (like **Levenshtein Distance** or Python's `thefuzz` library) to compare the user's query against the `Extracted_Names` and `Raw_Transcription_SV`.
*   **Scoring output:**
    *   Exact Match = 100%
    *   "Johan Andersson 1745" vs "Joh. Anders. 174?" = 85%
    *   Matches below 40% are hidden to reduce noise.

---

## 3. UX/UI Requirements (The Interface)

Since you are both the designer and user, your UI should prioritize *readability and speed*. Here is the layout architecture I recommend:

### A. The Dashboard (Batch Management)
*   **UI Elements:** A table showing your different "Batches" (e.g., "Rääkkylä Rippikirjat 1756-1960").
*   **Status Indicators:** Shows how many files in the batch are: `Pending`, `Processing`, or `Completed`.

### B. The Search Interface
*   **Search Bar:** A prominent, single input field that accepts complex queries (Name + Year + Village).
*   **Filters:** Toggles to search *only* within a specific Batch.
*   **Results List:** A sidebar or list showing thumbnails of the matching documents, sorted by **Match Score (Highest to Lowest)**.

### C. The Verification View (Split Screen - Critical UX)
This is where you will spend most of your time. Cognitive load must be low.
*   **Left Panel (The Source):** A high-resolution image viewer with Pan and Zoom capabilities (e.g., OpenSeadragon library). 
*   **Right Panel (The Data):**
    *   **Tab 1: Swedish (Transcription).** 
    *   **Tab 2: Finnish (Translation).** 
    *   **Highlighting:** If you searched "Johan", the word "Joh." should be highlighted in yellow in the text panel so your eyes find it instantly.

---

## 4. Technical Implementation Advice (Designer-to-Developer)

To build this quickly and effectively, here is a tech-stack recommendation based on your requirements:

1.  **Backend / AI:** Python. Use **FastAPI** or just basic Python scripts to handle the processing. Use Python's `thefuzz` library for calculating that 85% Match Score.
2.  **The AI Model:** I highly recommend testing **Claude 3.5 Sonnet** (via Anthropic API) against **GPT-4o**. In recent tests, Claude 3.5 has been incredibly good at reading messy handwriting and handling niche linguistic translations like Old Swedish to Finnish.
3.  **Frontend (UI):** 
    *   If you want to build a web app: **React** or **Vue** for the frontend, using a component library like Tailwind or Shadcn-UI so you don't have to design buttons from scratch.
    *   If you want something ultra-fast and Pythonic: Look into **Streamlit** or **Gradio**. You can build this entire UI (with image viewers and sidebars) using just Python in a few days.

## 5. Known Edge Cases to Handle ("Unhappy Paths")
*   **The AI hallucinates:** Sometimes Vision AI "makes up" text if the handwriting is completely destroyed. *Solution:* Always rely on the Left/Right split-screen. The AI is just a guide; your human eyes make the final ruling.
*   **API Rate Limits:** If you upload a batch of 50 images at once to OpenAI/Anthropic, you might hit a rate limit (Too Many Requests). *Solution:* Your script needs a built-in delay (e.g., process 1 image, wait 2 seconds, process next).