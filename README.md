# RiskShield

A bilingual (Arabic / English) GRC risk register tool. Add risks, score them by likelihood × impact, see them on a 5×5 heatmap, and generate a plain-text report.

**Live demo:** https://riskshield-wurud.netlify.app

## Features

- Add risks with name, affected asset, category, likelihood (1–5), impact (1–5) and treatment strategy
- Automatic risk score (likelihood × impact) and level: Low, Medium, High, Critical
- 5×5 heatmap that updates as risks are added
- Summary cards with the number of risks per level
- Suggested treatment action based on the risk level
- Plain-text report you can copy into a document
- Arabic and English interface with a language toggle (right-to-left layout in Arabic)
- Sample data button for a quick try
- Data is saved in your browser, so it stays after you close the page

## How it works

| Score (L × I) | Level |
|---|---|
| 1 – 4 | Low |
| 5 – 9 | Medium |
| 10 – 14 | High |
| 15 – 25 | Critical |

Treatment strategies follow the standard risk responses: Mitigate, Transfer, Accept, Avoid.

## How to use

1. Open the live demo.
2. Click **Load sample data** to see an example, or add your own risk.
3. Watch the heatmap and summary update.
4. Click **Generate report** and copy the text.

## Built with

HTML, CSS and vanilla JavaScript in a single file. No frameworks and no backend. Hosted on Netlify.

## Privacy

Everything runs in your browser. Your data is stored locally on your device and is never sent to a server.

## Author

Developed by **Wurud Alotaibi**, cybersecurity student interested in GRC.

- GitHub: https://github.com/wa357921-blip
- LinkedIn: https://www.linkedin.com/in/wurud-alotaibi-547560371
