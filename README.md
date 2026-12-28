# AI-Powered Digital Reading Library

The software design of a web platform where writers publish books, readers build a personal library, and an AI assistant helps with reading.

This is a **design project**: it contains UML diagrams and design decisions, not a working application.

Team project by Aya Zrein, Mathilda Stephan and Lynn El Hajj Omar.

## Main features designed

- **Readers:** search books, keep shelves, track progress, add notes, highlights and quotes, rate and review
- **Writers:** upload, modify and manage books, save drafts and read reviews
- **Admins:** manage users and books, approve or reject submissions
- **AI assistant:** explain passages, summarize chapters and recommend books, with a daily query limit

## Planned architecture

Three tiers: an HTML, CSS and JavaScript front end, a Java back end with a REST API, and an Oracle database.

## Design patterns

| Pattern | Where | Why |
|---|---|---|
| Singleton | database connection, AI client | one shared instance |
| Factory | users, AI services | object creation kept in one place |
| Decorator | highlights, notes and quotes on a book | add features without changing the book class |
| Observer | book status updates | writers are notified of approval or rejection |

## Use case diagram

![Use case diagram](diagrams/use-case.png)

## Class diagram

![Class diagram](diagrams/class-diagram.png)

## Sequence diagrams

### Upload a book

![Upload book](diagrams/sequence-upload-book.jpg)

### Ask the AI assistant

![Ask AI](diagrams/sequence-ask-ai.jpg)

### Modify a book

![Modify book](diagrams/sequence-modify-book.jpg)

The editable diagrams are in [source](source) and open in [draw.io](https://app.diagrams.net).
