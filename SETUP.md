# Setup Instructions

## Quick Start

1. **Extract Files**: Unzip the downloaded file to your preferred location
2. **Install Dependencies**: Run `npm install` in the project directory
3. **Start Development**: Run `npm run dev` to start the development server
4. **Open Browser**: Navigate to `http://localhost:5173`

## Development Workflow

### Making Changes

1. **Edit Components**: Modify `src/App.tsx` for main application logic
2. **Update Styles**: Edit Tailwind classes directly in components
3. **Add Features**: Create new components in the `src/` directory
4. **Test Changes**: The dev server will automatically reload

### Building for Production

```bash
npm run build
```

This creates a `dist/` folder with optimized files ready for deployment.

### Deployment Options

- **Netlify**: Drag and drop the `dist/` folder
- **Vercel**: Connect your Git repository
- **GitHub Pages**: Use the built files in `dist/`
- **Any Static Host**: Upload the contents of `dist/`

## Customization Guide

### Changing Colors

The app uses a purple/blue gradient theme. To customize:

1. **Primary Colors**: Update gradient classes like `from-purple-500 to-blue-600`
2. **Background**: Modify `bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900`
3. **Accent Colors**: Change `text-purple-400`, `border-purple-500/30`, etc.

### Adding New Analysis Metrics

1. **Update Interface**: Add new properties to `AnalysisResult` in `App.tsx`
2. **Mock Data**: Add corresponding values to `mockAnalysis`
3. **UI Components**: Create new metric cards in the results section

### Integrating Real API

Replace the mock analysis with actual API calls:

```typescript
const analyzeProfile = async (url: string): Promise<AnalysisResult> => {
  const response = await fetch('/api/analyze', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ profileUrl: url })
  });
  return response.json();
};
```

## Troubleshooting

### Common Issues

1. **Port Already in Use**: Change port with `npm run dev -- --port 3001`
2. **Dependencies Error**: Delete `node_modules` and run `npm install` again
3. **Build Errors**: Check TypeScript errors with `npm run lint`

### Performance Tips

- The app is optimized for fast loading
- Images are loaded from external CDNs
- Components use React best practices
- Tailwind CSS is purged for minimal bundle size

## File Structure Explanation

- **src/App.tsx**: Main component with all application logic
- **src/main.tsx**: React application entry point
- **src/index.css**: Global styles and Tailwind imports
- **index.html**: HTML template
- **package.json**: Project dependencies and scripts
- **vite.config.ts**: Vite bundler configuration
- **tailwind.config.js**: Tailwind CSS configuration
- **tsconfig.json**: TypeScript compiler settings