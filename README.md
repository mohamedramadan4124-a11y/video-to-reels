<img src="docs/banner.png" alt="Video to Reels banner" width="100%" />

# Video to Reels

Turns long videos into short reels with captions, in English or Arabic.

**Built with:** NestJS, TypeScript, PostgreSQL, Prisma, FFmpeg, Gemini, React and Docker

## What I built

- **Server:** a NestJS API with a PostgreSQL database, replacing an earlier Python server
- **Accounts:** sign-up, email confirmation, login and password reset
- **Private videos:** uploads with limits for each user, and links that expire
- **Video worker:** a background queue that turns speech into text, finds the best moments and makes captioned reels
- **Tests and Docker:** 74 automated tests, and a setup for putting it online

The website and original version are by [J0EX9](https://github.com/J0EX9).

## Screenshots

![Studio with two suggested clips, their scores and previews](docs/studio.jpg)

![Editor with a clip preview, caption words, caption styles and a timeline](docs/editor.jpg)

*Screenshots use a sample video with example scores.*

## How it works

```mermaid
flowchart LR
  W[Website] --> A[API]
  A --> D[(PostgreSQL)]
  A --> F[(Private files)]
  D --> K[Video worker]
  K --> F
  K --> S[Speech to text]
  K --> G[Gemini chooses moments]
  K --> M[FFmpeg makes the reel]
```

Uploading, choosing clips, editing captions and making reels work. YouTube links and some extra screens are not finished.

## Code

The code is private. This page shows what the project does, and I can walk through the code in an interview.
