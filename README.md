# Workshop Idea Coach — The Rock · St Paul Coptic Service

A single-page workshop planning workbench and searchable idea library designed for servants and session leaders in **The Rock · St Paul Coptic Service**[cite: 1].

## What's Inside

- **`index.html`** (renamed from `Rock Workshop Coach (4).html`): Self-contained web app with light/dark theme support, Coptic-inspired visual styling, and two main tabs[cite: 1]:
  - **Plan a workshop**: Guided form covering *Topic or lesson*, *Objective*, *Age group*, *Answer language*, *Session date*, *Minutes*, and *Participants*, plus expandable *More options* (kind of learning, table/timeline counts, space/materials, style of ideas, and *Must include* formats), a conversation thread, and a follow-up composer[cite: 1].
  - **Idea bank**: Search and filter ideas by origin, age, and keyword, or pull a random prompt with **Surprise me**[cite: 1].
- **Embedded `libpack` Dataset**: A JSON block (`<script id="libpack" type="application/json">`) containing categorized Coptic and patristic topics (such as *Existence of God and creation*, *Faith and science*, *The Bible and the Gospels*, *Divinity of Christ and the Incarnation*, *The Holy Trinity*, *The Cross, Redemption and the Resurrection*, *Pain, suffering and trials*, *The Apostles*, *St Mark*, *Martyrs*, *Early Apologists*, *Heresies*, *Ecumenical councils*, *St Athanasius*, *The School of Alexandria*, *Desert Fathers and monasticism*, *St Mary the Theotokos*, *Liturgy and the sacraments*, *Prayer and fasting*, and *Holy Tradition*) along with book metadata and text snippets[cite: 1].

## Service Defaults & Workshop Structure

The coach is set up around standard service expectations[cite: 1]:
- **Default session length & group size**: ~30 minutes and ~20 participants[cite: 1].
- **No lecture until the Conclusion**: Keeps sessions interactive until the closing synthesis[cite: 1].
- **Core planning elements**: VAK/KSA alignment, materials, references, and a close featuring a recap, takeaway, and prayer[cite: 1].

## How to Use

1. Open `index.html` in a browser (or visit your hosted GitHub Pages URL).
2. Switch between light and dark mode as needed.
3. Use **Plan a workshop** to enter your session parameters and iterate with follow-up prompts, or browse **Idea bank** to filter topics and spark ideas[cite: 1].

## Updating the `libpack` Content

To add or edit topics, references, or snippets:
1. Open `index.html` and locate `<script id="libpack" type="application/json">`[cite: 1].
2. Edit the JSON carefully while preserving valid JSON syntax and existing topic/reference structure[cite: 1].
3. Test the **Idea bank** search and filters in a browser before committing changes.

## Sharing & Hosting (Optional)

- **Repository**: Keep private if your topics, notes, or resources are meant strictly for internal service leaders.
- **GitHub Pages**: Enable Pages in repository **Settings → Pages** (deploy from the `main` branch, root directory) to share a live web link with your team.