# LinkedIn Auditor - AI-Powered Profile Analysis

A modern web application that analyzes LinkedIn profiles and provides AI-powered insights and recommendations for professional growth.

## Features

- **Profile Analysis**: Comprehensive evaluation of LinkedIn profile completeness
- **Content Quality Assessment**: Review of posts, articles, and engagement
- **Network Strength Analysis**: Evaluation of professional connections and networking
- **Activity Level Monitoring**: Assessment of platform engagement and consistency
- **AI-Powered Recommendations**: Personalized suggestions for profile optimization
- **Professional Scoring System**: 0-100 scale scoring across multiple dimensions

## Tech Stack

- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS with custom gradients and animations
- **Icons**: Lucide React
- **Build Tool**: Vite
- **Development**: Hot reload with Vite dev server

## Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. Extract the project files to your desired directory
2. Navigate to the project directory:
   ```bash
   cd linkedin-auditor
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

5. Open your browser and navigate to `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Project Structure

```
src/
├── App.tsx          # Main application component
├── main.tsx         # Application entry point
├── index.css        # Global styles and Tailwind imports
└── vite-env.d.ts    # Vite type definitions

public/
└── vite.svg         # Vite logo

Configuration files:
├── package.json     # Dependencies and scripts
├── tsconfig.json    # TypeScript configuration
├── vite.config.ts   # Vite configuration
├── tailwind.config.js # Tailwind CSS configuration
├── postcss.config.js  # PostCSS configuration
└── eslint.config.js   # ESLint configuration
```

## Design Features

- **Dark Theme**: GitHub Copilot-inspired color scheme
- **Glassmorphism**: Modern backdrop blur effects
- **Responsive Design**: Optimized for mobile, tablet, and desktop
- **Smooth Animations**: Micro-interactions and transitions
- **Professional Typography**: Clean, readable font hierarchy
- **Gradient Accents**: Purple/blue gradients throughout the interface

## Usage

1. Enter a LinkedIn profile URL in the format: `https://www.linkedin.com/in/username`
2. Click "Analyze Profile" to start the AI analysis
3. View comprehensive results including:
   - Overall profile score
   - Individual metric scores (Profile Completeness, Content Quality, Network Strength, Activity Level)
   - Detailed strengths and areas for improvement
   - Actionable recommendations

## Customization

The application is built with modularity in mind. You can easily:

- Modify the scoring algorithm in the `mockAnalysis` object
- Customize the color scheme by updating Tailwind classes
- Add new analysis metrics by extending the `AnalysisResult` interface
- Integrate with real LinkedIn API (requires authentication setup)

## Future Enhancements

- Real LinkedIn API integration
- User authentication and profile saving
- Historical analysis tracking
- Export reports to PDF
- Competitor analysis features
- Industry-specific recommendations

## License

This project is open source and available under the MIT License.

## Support

For questions or support, please refer to the documentation or create an issue in the project repository.