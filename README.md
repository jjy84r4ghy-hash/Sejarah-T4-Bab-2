# 《The Seven Lost Scrolls》 (七卷天书)

An interactive, replayable Chinese Wuxia RPG educational web experience built for **Sejarah Bab 2: Kebangkitan Nasionalisme (2.1 – 2.7)**.

## Features
- **Cinematic Prologue**: Fall of Qinghe Village, burning village sequence, and "Years later…" transition introducing **Shen Moyan (沈墨言)**.
- **7 Wuxia Realms & Complete Ancient Scrolls**:
  1. Bamboo Forest Village — *2.1 Maksud Nasionalisme*
  2. Misty Mountain Temple — *2.2 Perkembangan Idea Nasionalisme di Barat*
  3. Ancient Imperial Library — *2.3 Perkembangan Nasionalisme di Asia*
  4. Abandoned Water Pavilion — *2.4 Perkembangan Nasionalisme di Asia Tenggara*
  5. Snow-Covered Mountain Pass — *2.5 Kesedaran Nasionalisme di Negara Kita*
  6. Forgotten Ancient City — *2.6 Faktor Kemunculan Gerakan Nasionalisme*
  7. The Blood Moon Valley — *2.7 Perkembangan Nasionalisme*
- **Interactive Scroll Reader**: Highlighted keywords, expandable fact cards, scroll reading progress tracker, and per-chapter comprehension trials (kuiz).
- **Special Chapter 7 Emotional Scene**: Dramatic farewell featuring **Lin Qingxuan (林清雪)** with tear animations before unlocking Crimson Peak.
- **Interactive Final Boss Battle**: Confront **Lord Xue Ming (血冥尊主)** with HP bars, sword slash FX, flashback sequence, quiz-powered attacks, counterattacks, and a finishing move leading to a cinematic victory epilogue.
- **Built-in Web Audio API Wuxia Soundtrack**: Procedural Guzheng, Dizi, Erhu, war drums, and sword clash sound effects with mute toggle and volume control (no broken external audio links).
- **Full Replayability & Persistence**: Uses `localStorage` to remember completed scrolls, revisit chapters, replay the prologue or boss battle, and reset progress anytime.

## Project Files
- `index.html` — Structure for all screens (Title, Prologue, Jianghu Map, Chapter Scroll Reader, Emotional Scene, Boss Battle).
- `style.css` — Wuxia visual design, parchment scrolls, animations, slash FX, and responsive layouts.
- `script.js` — Complete 2.1–2.7 Sejarah notes, SVG characters & backdrops, procedural audio engine, quiz system, combat engine, and `localStorage` state.

## How to Deploy on GitHub Pages
1. Create a new public repository on GitHub (e.g., `seven-lost-scrolls`).
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the root of the repository (all paths are relative).
3. Go to your repository **Settings** → **Pages**.
4. Under **Build and deployment** → **Source**, select **Deploy from a branch**.
5. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
6. Wait 1–2 minutes and open your live link at `https://<your-username>.github.io/seven-lost-scrolls/`.
