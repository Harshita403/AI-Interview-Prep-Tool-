# AI Interview Prep Tool

An AI-powered interview preparation tool that helps users prepare for specific job roles by analyzing their resume and job description.

## Features

- User authentication (Register/Login)
- Upload resume (PDF)
- Extract text from resume
- Analyze resume with job description using Google Gemini AI
- Generate:
  - Match Score
  - Technical Questions
  - Behavioral Questions
  - Day-wise Study Plan
- Download AI-generated tailored resume (PDF)

## Tech Stack

- Frontend: React
- Backend: Node.js, Express
- AI: Google Gemini API
- Other: PDF parsing libraries

## How It Works

1. User logs in and uploads resume
2. Provides target job description
3. System extracts resume content
4. Data is sent to Gemini AI
5. AI returns analysis and recommendations
6. User can download a tailored resume

## Installation

```bash
git clone https://github.com/Harshita403/AI-Interview-Prep-Tool-.git
cd AI-Interview-Prep-Tool-
npm install
