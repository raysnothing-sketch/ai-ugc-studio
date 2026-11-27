# AI UGC Studio

Private web application for AI-assisted marketing content production.

## For recruiters (DE/EN)

- **Role/Focus**: Full-stack product engineering (Next.js/TypeScript), secure backend patterns, AI/media workflow integration.
- **What I built**: a single platform combining product analysis, script generation, UGC/cinematic workflows, creative assets, client/project tracking, and business modules.
- **Engineering highlights**: Zod validation, HMAC-SHA256 session handling, IP rate limiting, upload magic-byte checks, Drizzle/Turso persistence, Cloudflare R2 media storage, Remotion 9:16 compositions.

## Features (from implemented modules)

- **Dashboard**: active clients/projects/campaigns/revenue indicators, recent projects, priority tasks, activity log.
- **Marketing Intelligence**: multi-source input (URL, description, image, document) and structured marketing dossier generation.
- **Client & Project Manager**: client records, project tracking, deliverables/budgets, synced API data.
- **AI UGC Studio**: 4-step flow (Script -> Actor -> Customization -> Preview), 6 UGC formats, script editor, Remotion 9:16 preview with captions.
- **Cinematic Video Studio**: 4-step flow (Concept -> Preproduction -> Generation -> Editing), storyboard/camera/lighting prompts.
- **Creative Studio & Brand Kit**: ad visual generation (1:1, 9:16, 16:9), brand palette/typography/tone.
- **Social Media Manager**: editorial calendar, publication pipeline, caption/hashtag generation.
- **Freelance Business Manager**: quotes, invoices, payments, services, revenue tracking.
- **Portfolio & Delivery**: gallery, secure sharing links, client delivery packs.
- **Product-to-Ad workflow**: orchestrated pipeline from product extraction to script/TTS/video generation and packaging.

## Tech stack

- **Frontend/Server**: Next.js 15.5.29 (App Router), React 18.3.1, TypeScript 5.6
- **Validation/Security**: Zod 4, HMAC-SHA256 sessions, rate limiting, upload magic-byte validation
- **Data/Storage**: LibSQL/Turso, Drizzle ORM, Cloudflare R2
- **Video**: Remotion Player & React compositions (9:16)
- **AI providers**: HeyGen v2, ElevenLabs, OpenAI TTS, Runway, MuseTalk

## Local development

```bash
npm install
npm run dev
npm run build
npm start
```

## Notes for German recruiters

Dieses Projekt zeigt praxisnahe Full-Stack-Entwicklung mit Fokus auf produktionsnahe Workflows, Sicherheit am Backend (Validierung, Session-Handling, Rate Limiting, Upload-Prüfungen) und Integration externer KI-/Media-Dienste. Die Beschreibung oben ist bewusst faktenbasiert und orientiert sich an den im Repository dokumentierten Modulen und Technologien.
