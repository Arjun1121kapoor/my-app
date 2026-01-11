# Photext - Image & PDF Text Editor

A full-stack web application for extracting, editing, and AI-powered rewriting of text from images and PDFs.

## Features

- **Image/PDF Upload**: Upload images or PDFs to extract text
- **OCR Processing**: Automatic text extraction using Tesseract.js or PaddleOCR
- **Text Editing**: Edit extracted text directly on the image using Fabric.js
- **AI Rewrites**: Generate alternative versions of text using Google Gemini API
- **Export**: Download edited images as PNG or PDF
- **Credit System**: Usage-based credit tracking
- **Authentication**: Email/SMS OTP-based authentication

## Tech Stack

### Frontend
- Next.js 14 with App Router
- React 18
- TypeScript
- Tailwind CSS
- Fabric.js for canvas editing
- pdf.js for PDF handling

### Backend
- NestJS
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT Authentication

### Infrastructure
- Cloudflare R2 for file storage
- Google Generative AI (Gemini free tier)
- Docker & Docker Compose for local development

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL 15+
- Docker (optional)

### Installation

1. Clone the repository
```bash
git clone <repo>
cd photext-site
```

2. Set up environment variables
```bash
cp .env.example .env
```

3. Install dependencies
```bash
cd frontend && npm install
cd ../backend && npm install
```

### Development

#### Using Docker Compose (Recommended)
```bash
docker-compose up
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001

#### Manual Setup

**Backend**
```bash
cd backend
npm install
npx prisma migrate dev
npm run dev
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

## Project Structure

```
photext-site/
├── frontend/          # Next.js application
│   ├── app/          # App Router pages
│   ├── components/   # React components
│   ├── lib/          # Utilities & API client
│   └── public/       # Static assets
├── backend/          # NestJS API server
│   ├── src/
│   │   ├── auth/     # Authentication
│   │   ├── files/    # File upload & storage
│   │   ├── ocr/      # OCR processing
│   │   ├── ai/       # AI rewrite logic
│   │   ├── export/   # Export functionality
│   │   ├── credits/  # Credit system
│   │   └── prisma/   # Database service
│   └── prisma/       # Database schema
├── docker-compose.yml
└── .env.example
```

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/send-otp` - Send OTP via email/SMS

### Files
- `POST /api/files/upload` - Upload file, returns file ID
- `GET /api/files/:id/ocr` - Get OCR data with bounding boxes

### AI
- `POST /api/ai/rewrite` - Rewrite text with AI

### Export
- `POST /api/export/image` - Export as PNG
- `POST /api/export/pdf` - Export as PDF

### Credits
- `GET /api/credits/balance/:userId` - Get user credits
- `POST /api/credits/deduct` - Deduct credits
- `POST /api/credits/add` - Add credits

## Configuration

Edit `.env` file with your credentials:
- Database connection string
- JWT secret
- Cloudflare R2 credentials
- Google AI API key
- SMTP configuration

## Development Workflow

1. Make changes to code
2. Backend auto-reloads with `npm run dev`
3. Frontend hot-reloads with `npm run dev`
4. Test API endpoints using Postman or curl

## Database Migrations

Generate migrations after schema changes:
```bash
cd backend
npx prisma migrate dev --name "description"
```

View database UI:
```bash
npx prisma studio
```

## Deployment

### Vercel (Frontend)
```bash
npm run build
vercel deploy
```

### Railway/Render (Backend)
```bash
npm run build
# Follow platform-specific deployment instructions
```

## License

MIT

## Support

For issues or questions, please open an issue on GitHub.
