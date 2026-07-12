# CodeX

CodeX is a full-stack coding platform that provides an interactive code editor, AI-powered learning features, and real-time code execution.

## Key Features

- **Interactive Code Editor**: Powered by Monaco Editor for a professional coding experience
- **Code Execution**: Supports Python, JavaScript, C++, and Java via Judge0 API integration
- **AI-Powered Learning**:
  - Code tips and analysis using Google Gemini API
  - Personalized 7-day learning roadmaps
  - Custom quiz generation
- **Modern UI**: Built with Tailwind CSS and shadcn/ui components
- **Responsive Panels**: Resizable panels for efficient workspace management

## Tech Stack

- **Framework**: Next.js 16.0.6
- **Language**: JavaScript
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui (Radix UI)
- **Code Editor**: Monaco Editor (@monaco-editor/react)
- **API Services**:
  - Judge0 API for code compilation and execution
  - Google Gemini API for AI features
- **Utilities**: Axios, Zod, Class Variance Authority, clsx, Tailwind Merge
- **Animations**: motion, tw-animate-css
- **Icons**: Lucide React

## Project Structure

- `src/app`: App router pages and API routes
  - `api/compile`: Judge0 API integration for code execution
  - `api/learn`: AI-powered learning features (tips, roadmap, quiz)
  - `editor`: Code editor page
- `src/components`: React components
  - `common`: Navbar and common UI components
  - `cores`: Core components (Editor, LearnX, Console)
  - `ui`: shadcn/ui components
- `src/lib`: Utility functions and API service

## Getting Started

First, set up your environment variables in `.env.local`:

```env
JUDGE0_API_URL=https://judge0-ce.p.rapidapi.com
JUDGE0_API_KEY=your_judge0_api_key
GEMINI_API_KEY=your_gemini_api_key
```

Then, install dependencies and run the development server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000/editor](http://localhost:3000/editor) to use the code editor.

## Project Description

Full-stack coding platform with interactive Monaco code editor, multi-language (Python, JavaScript, C++, Java) execution via Judge0 API, and AI-powered learning features using Google Gemini API. Includes 4 REST APIs for code compilation, code analysis tips, personalized 7-day roadmaps, and custom quiz generation. Built in 4-5 hours for a college competition, leveraging AI assistance for rapid development. Built with Next.js, Tailwind CSS, and shadcn/ui components for a modern, responsive user interface.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
