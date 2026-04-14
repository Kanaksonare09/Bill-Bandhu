# 💸 BillBandhu — Your Smart Expense Companion

**BillBandhu** is a modern, AI-powered expense splitting web application designed to simplify group finances. From scanning receipts to instant UPI settlements, BillBandhu handles the math so you can focus on the fun.

## ✨ Features

- 📸 **AI Bill Scanning**: Advanced OCR automatically extracts items, quantities, and prices from receipt photos.
- 🤝 **Smart Splitting**: Fair allocation based on individual consumption with automatic tax and tip distribution.
- ⚡️ **Instant Settlements**: One-click UPI payments with real-time tracking and notifications.
- 👥 **Group Management**: Organize expenses seamlessly across roommates, college friends, or family groups.
- 🏆 **Rewards & Achievements**: Earn points, level up, and unlock achievements for smart financial habits.
- 📊 **Detailed Analytics**: Track where your money goes with visual charts and actionable insights.

## 💻 Tech Stack

### Frontend
- **Framework**: Next.js (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui (Radix UI primitives)
- **Icons**: Lucide React
- **Charts**: Recharts

### Data Science & AI (OCR & Receipt Parsing)
- **Computer Vision**: OpenCV (image preprocessing, filtering, & text localization)
- **OCR Extraction**: Tesseract OCR / Google Cloud Vision API (text extraction from receipt photos)
- **Natural Language Processing**: Hugging Face Transformers / GPT-4 Vision / Gemini (Named Entity Recognition for receipt layout parsing, itemization, and tax calculation)
- **Machine Learning Backend**: Python, FastAPI / Flask (for serving inference endpoints)
- **Data Processing & Analytics**: Pandas, NumPy (for transaction clustering and spending insights)

## 🚀 Getting Started

Follow these steps to run the application locally:

### Prerequisites
- Node.js (v18 or higher)
- npm, yarn, or pnpm

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Kanaksonare09/Bill-Bandhu.git
   cd Bill-Bandhu
   ```

2. Install dependencies (the project uses `pnpm` based on `pnpm-lock.yaml`):
   ```bash
   pnpm install
   ```

3. Start the development server:
   ```bash
   pnpm run dev
   ```

4. Open your browser and navigate to `http://localhost:3000`.



