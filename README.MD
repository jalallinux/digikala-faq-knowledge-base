# Digikala FAQ Knowledge Base

A Persian FAQ knowledge base collected from public Digikala FAQ pages and stored as Markdown files.

The repository is intended for search, data exploration, retrieval augmented generation, support assistant prototypes, and Persian language model experiments.

## Dataset Snapshot

| Metric | Value |
|---|---:|
| FAQ articles | 1,708 |
| FAQ categories | 280 |
| Primary language | Persian |
| Article format | Markdown with embedded HTML |
| Source structure | One Markdown file per FAQ question |

For the full category list, see [Categories.MD](Categories.MD).

## Repository Layout

```text
.
|-- README.MD
|-- Categories.MD
`-- faq/
    `-- <category>/
        `-- <question-id>.md
```

Each category directory under `faq/` contains the FAQ articles for that category. File names are based on Digikala FAQ question IDs.

## Article Format

Each FAQ article starts with a metadata table followed by an answer section.

```markdown
| Field | Value |
|---|---|
| id | 9 |
| category | روند ثبت سفارش |
| link | https://www.digikala.com/faq/question/9/ |
| question | میتوانم بجای خودم ، شخص دیگری برای تحویل سفارش معرفی کنم ؟ |
| category icon link | https://... |

## Answer

<p>...</p>
<figure><img src="..." alt=""></figure>
```

Common metadata fields:

| Field | Description |
|---|---|
| `id` | Original FAQ question ID |
| `category` | FAQ category name |
| `link` | Original public FAQ URL |
| `question` | User-facing question text |
| `category icon link` | Category icon URL when available |

The answer body may include HTML paragraphs, images, figures, and video references.

## Common Uses

- Build a Persian customer support chatbot.
- Create a RAG knowledge base for Open WebUI, LangChain, LlamaIndex, Qdrant, or similar tools.
- Index public support content for search and analytics.
- Prepare Persian question-answer data for evaluation or fine-tuning experiments.

## Suggested Ingestion Workflow

1. Read every Markdown file under `faq/`.
2. Parse the metadata table for `id`, `category`, `link`, and `question`.
3. Extract and clean the `## Answer` section.
4. Preserve the original source URL for attribution.
5. Chunk long answers only after removing or normalizing HTML.
6. Store category, question ID, source URL, and media references as metadata in your vector database or search index.

## Notes

- The FAQ content, images, videos, trademarks, and source URLs remain the property of their respective owners.
- This repository is provided for research, educational, and AI development use.
- Users are responsible for complying with the original website terms of service and copyright policies.
