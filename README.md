<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Agentik - AI Agent Design System

A modern React application showcasing an AI agent interface with smart actions, auto-resolution, and agent assistance capabilities. Built with TypeScript, Vite, and Tailwind CSS for a responsive and performant user experience.

## ✨ Features

- **Smart Actions**: Execute actions like refunds, plan changes, and CRM updates
- **Auto-Resolve**: Deflection and safe auto-resolution with guardrails
- **Agent Assist**: Suggested replies, brand tone management, cited knowledge, and macros
- **Modern UI/UX**: Clean design system with responsive layout
- **Performance Optimized**: Built with Vite for fast development and production builds

## 🛠 Tech Stack

- **Frontend**: React 19.2.3 with TypeScript
- **Build Tool**: Vite 6.2.0
- **Styling**: Tailwind CSS 3.4.17
- **3D Graphics**: Three.js 0.160.0
- **Development**: PostCSS with Autoprefixer

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd agentik
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env.local` file in the root directory and add:
   ```
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. Run the development server:
   ```bash
   npm run dev
   ```

5. Open your browser and navigate to `http://localhost:5173`

## 📦 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## 🏗 Project Structure

```
agentik/
├── components/          # Reusable UI components
│   ├── Card.tsx        # Feature cards
│   ├── TopBar.tsx      # Navigation header
│   ├── Hero.tsx        # Hero section
│   ├── Performance.tsx # Performance metrics
│   ├── Infrastructure.tsx # Infrastructure showcase
│   └── ...             # Other components
├── App.tsx             # Main application component
├── index.tsx           # Application entry point
├── types.ts            # TypeScript type definitions
├── tailwind.config.js  # Tailwind CSS configuration
└── vite.config.ts      # Vite build configuration
```

## 🎨 Design System

The application uses a custom design system with:
- **Color Palette**: Charcoal backgrounds with paper-white text
- **Typography**: Sans-serif fonts for readability
- **Grid System**: Responsive grid layouts
- **Components**: Modular and reusable React components
- **Icons**: Custom SVG icons for various features

## 🔧 Configuration

- **TypeScript**: Configured for strict type checking
- **Tailwind CSS**: Custom theme with extended colors and utilities
- **Vite**: Optimized build configuration with React plugin
- **PostCSS**: Automatic vendor prefixing

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🔗 Links

- [Report Issues](https://github.com/Adams-404/agentik/issues)
- [Request Features](https://github.com/Adams-404/agentik/issues)
