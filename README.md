# 🎬 CaptionFlow AI

> AI-powered video caption generation and editing platform built using MERN, GraphQL, AI transcription, and FFmpeg.

CaptionFlow AI helps creators automatically generate captions from video clips, customize subtitle styles, and export production-ready videos optimized for Instagram Reels, YouTube Shorts, TikTok, podcasts, and marketing content.

---

# 🚀 Features

## 🎥 Video Upload
- Upload MP4, MOV, and short-form videos
- Drag & drop upload support
- Secure cloud storage
- Upload progress tracking

---

## 🤖 AI Caption Generation
- AI speech-to-text transcription
- Automatic subtitle timing
- Multi-language caption support
- Real-time caption processing

---

## ✍️ Advanced Caption Editor
- Edit subtitle text
- Modify timings
- Split and merge captions
- Timeline-based editing
- Live subtitle preview

---

## 🎨 Caption Styling
- TikTok-style captions
- YouTube Shorts captions
- Podcast subtitle styles
- Custom fonts and colors
- Highlighted keywords
- Emoji captions
- Animated subtitles

---

## ⚡ Video Rendering Engine
- FFmpeg-powered rendering
- Burn subtitles directly into videos
- HD export support
- Optimized processing pipeline

---

# 🏗️ Tech Stack

## Frontend
- React.js
- Next.js
- TypeScript
- Tailwind CSS
- Apollo Client
- Zustand

---

## Backend
- Node.js
- Express.js
- GraphQL
- Apollo Server
- MongoDB
- Mongoose
- Redis
- BullMQ

---

## AI & Video Processing
- OpenAI Whisper
- FFmpeg

---

## Cloud & Deployment
- AWS S3
- Docker
- Vercel
- Railway / AWS

---

# 🧠 System Architecture

```text
Frontend (Next.js)
        ↓
Apollo Client
        ↓
GraphQL API Server
        ↓
Authentication Layer
        ↓
MongoDB Database
        ↓
Queue Processing (BullMQ)
        ↓
AI Caption Service
        ↓
FFmpeg Rendering Workers
        ↓
AWS S3 Storage
