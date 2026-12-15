# Timeline Studio

[**Open Timeline Studio**](https://swetlana-ai.github.io/timeline-studio/)

![Timeline Studio preview](https://raw.githubusercontent.com/Swetlana-AI/Swetlana-AI/main/previews/timeline-studio.png)

**A free, minimalist, interactive timeline maker with AI-friendly JSON import and SVG, PNG, CSV and Markdown export.**

Create, explore and publish chronological timelines directly in your browser. Timeline Studio is a standalone HTML app built with vanilla JavaScript, CSS and SVG. No accounts, installation, API keys, backend or external libraries required.

[Made by Swetlana AI](https://swetlanaai.com/)

## Features

- **Interactive horizontal timeline:** zoom in and out, drag to pan, jump to today or fit all events into view.
- **Event editor:** add, edit and delete events, with optional end dates, categories, custom colors, descriptions and notes.
- **Hover descriptions:** reveal the context and significance of an event without cluttering the timeline.
- **AI-compatible JSON import:** paste a generated timeline or upload a JSON file.
- **Built-in JSON help:** expandable instructions, a copyable template and a ready-to-use AI prompt.
- **Five export formats:** JSON, CSV, Markdown, SVG and PNG.
- **Local autosave:** keep the active timeline between sessions when browser storage is available.
- **Offline-capable:** the downloaded HTML file runs locally without network dependencies.
- **Example timeline:** explore a brief history of computing with annotated, color-coded events.

## Getting started

Open the hosted GitHub Pages site, or download `index.html` and open it directly in a modern browser.

| Action | Control |
| --- | --- |
| Zoom | Scroll or use the + / − buttons |
| Navigate | Drag horizontally |
| Add an event | Click **+ Add event** or double-click empty timeline space |
| Read a description | Hover over an event |
| Edit an event | Click its label or its entry in the list |
| View the entire timeline | Click **Fit all** |
| Jump to the present | Click **Today** |
| Explore a sample | Click **Example** |
| Start from scratch | Click **New timeline** |

## Import timelines with JSON or AI

You can create a complete timeline in seconds using an LLM such as ChatGPT, Claude or Gemini. Open **Import**, expand **Help: create a timeline with JSON or AI**, and copy the built-in prompt. Replace the topic and date range, then paste the generated JSON into Timeline Studio.

### JSON template

```json
{
  "title": "The evolution of artificial intelligence",
  "events": [
    {
      "date": "1950",
      "title": "The imitation game",
      "category": "Theory",
      "color": "#365d8d",
      "description": "Alan Turing proposes the imitation game as a way to investigate machine intelligence.",
      "notes": "Source: Computing Machinery and Intelligence (1950)."
    },
    {
      "date": "1956",
      "title": "Dartmouth workshop",
      "category": "Research",
      "color": "#a65d57",
      "description": "A summer research workshop helps establish artificial intelligence as a field."
    },
    {
      "date": "2022-11-30",
      "title": "ChatGPT launches",
      "category": "Products",
      "color": "#367c71"
    }
  ]
}
```

Only `date` and `title` are required for each event.

| Field | Description |
| --- | --- |
| `date` | Start date: `YYYY`, `YYYY-MM` or `YYYY-MM-DD` |
| `title` | Short event label |
| `end` | Optional end date for a period, using the same date formats |
| `category` | Optional thematic grouping |
| `color` | Optional hexadecimal color, such as `#365d8d` |
| `description` | Context displayed on hover |
| `notes` | Additional information or source references |

Import accepts a JSON file or pasted JSON. Remove Markdown code fences before pasting. Verify AI-generated dates and sources independently. Year-only and month-only dates represent approximate precision and are positioned at the beginning of that year or month.

**Important:** importing a timeline replaces the active one. Export your current project as JSON first if you want to keep it.

## Export formats

| Format | Best for |
| --- | --- |
| JSON | Backups, editable projects, reimporting and sharing data |
| CSV | Excel, Numbers, Google Sheets and data analysis |
| Markdown | Articles, research notes, Obsidian and LLM workflows |
| SVG | Scalable vector graphics for publications and websites |
| PNG | Social media, presentations and blog illustrations |

Data exports include the complete timeline. SVG and PNG capture the current visible timeline, so adjust zoom and positioning before exporting. PNG is rendered at 2× the displayed dimensions. Hover descriptions are preserved in data exports, not rendered as expanded tooltips in image exports.

## Use cases

- Historical timelines and educational resources
- Journalism, investigative research and fact mapping
- Technology history and AI development timelines
- Company milestones, product launches and funding histories
- Personal histories, biographies and family research
- Project milestones and creative planning
- Fictional worldbuilding and narrative chronology
- Visual material for articles, presentations and social media

## Self-hosting on GitHub Pages

1. Place `index.html` at the root of your repository.
2. In the repository settings, open **Pages**.
3. Choose **Deploy from a branch**, select your publishing branch and the root directory, then save.
4. Open the published URL once deployment completes.

No build step, package manager or server configuration is needed.

## Privacy and storage

Timeline Studio processes events in your browser and does not send timeline data to an application backend. The built-in AI prompt is for copying into an external AI service of your choice; no AI service is called automatically.

The active project is saved using browser local storage where available. This is not cloud sync or a permanent backup. Clearing browser data, switching browsers, or changing the hosting origin may make saved data inaccessible. Keep JSON backups of important projects.

## Built with

HTML · CSS · Vanilla JavaScript · SVG · Canvas · Local Storage

## Author

**Swetlana AI** — [swetlanaai.com](https://swetlanaai.com/)

## License

No license has been specified yet.
