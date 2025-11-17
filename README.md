# 🐱 Cat Gallery - Astro Static Site

A beautiful, responsive cat gallery built with Astro, featuring smooth page transitions, dark mode support, and customizable themes.

## 📋 Assignment Information

This project fulfills the requirements for **CSE 134B HW4 - Part 5 (SSG First Steps)** and includes both extra credit features:
- ✅ View Transition API integration
- ✅ Customizable theme colors functionality

## 🌟 Features

- **Static Site Generation**: Built with Astro for optimal performance and SEO
- **Responsive Design**: Fully responsive layout that works on all devices
- **Dark Mode Support**: Toggle between light and dark themes with localStorage persistence
- **View Transitions**: Smooth page transitions using Astro's View Transition API
- **Customizable Themes**: Choose from preset themes or create custom color schemes
- **Accessible**: Built with semantic HTML and ARIA labels
- **Optimized Images**: Lazy loading for improved performance
- **Component-Based**: Reusable layouts and components for maintainability

## 🚀 Quick Start

### Prerequisites

- Node.js (even-numbered version recommended, e.g., v18, v20, v22)
- npm or yarn

### Installation

\`\`\`bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
\`\`\`

## 📁 Project Structure

\`\`\`text
/
├── public/
│   ├── cats/              # Cat images (50 photos)
│   └── favicon.svg
├── src/
│   ├── components/        # Reusable components
│   │   ├── Gallery.astro
│   │   ├── Navigation.astro
│   │   ├── ThemeToggle.astro
│   │   └── ThemeCustomizer.astro
│   ├── layouts/           # Page layouts
│   │   └── BaseLayout.astro
│   ├── pages/             # Routes/pages
│   │   ├── index.astro    # Home page
│   │   ├── gallery.astro  # Full gallery
│   │   └── about.astro    # About page
│   ├── styles/            # Global styles
│   │   └── global.css
│   └── utils/             # Utility functions
│       └── catImages.ts
├── astro.config.mjs
├── package.json
└── tsconfig.json
\`\`\`

## 🎨 Design System

The site uses CSS custom properties for a consistent design system:

- **Colors**: Primary (teal), Secondary (lavender), Accent (yellow)
- **Typography**: Lora font from Google Fonts
- **Spacing**: Consistent spacing scale (xs, sm, md, lg, xl)
- **Responsive**: Mobile-first design with breakpoints at 430px, 1024px, and 1920px

## 🧞 Commands

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| \`npm install\`             | Installs dependencies                            |
| \`npm run dev\`             | Starts local dev server at \`localhost:4321\`      |
| \`npm run build\`           | Build your production site to \`./dist/\`          |
| \`npm run preview\`         | Preview your build locally, before deploying     |
| \`npm run astro ...\`       | Run CLI commands like \`astro add\`, \`astro check\` |
| \`npm run astro -- --help\` | Get help using the Astro CLI                     |

## 🌐 Deployment

This site is designed to be deployed on Cloudflare Pages, but can be deployed to any static hosting service.

### Cloudflare Pages Deployment

1. Push your code to a GitHub repository
2. Log in to [Cloudflare Pages](https://pages.cloudflare.com/)
3. Click "Create a project" and connect your GitHub repository
4. Configure build settings:
   - **Build command**: \`npm run build\`
   - **Build output directory**: \`dist\`
5. Click "Save and Deploy"

### Other Deployment Options

- **Netlify**: Connect repository and set build command to \`npm run build\`
- **Vercel**: Import project and Vercel will auto-detect Astro
- **GitHub Pages**: Use the Astro GitHub Pages adapter

## 🎯 Extra Credit Features

### 1. View Transition API (5 pts)

The site implements Astro's View Transition API for smooth page transitions:

- **Implementation**: Added \`<ViewTransitions />\` component to BaseLayout
- **Effect**: Smooth fade transitions between pages
- **Browser Support**: Works in Chromium-based browsers (Chrome, Edge)
- **Graceful Degradation**: Falls back to normal navigation in unsupported browsers

**How to test**: Navigate between pages (Home → Gallery → About) in Chrome or Edge to see smooth transitions.

### 2. Customizable Theme Colors (5 pts)

Users can customize the site's color scheme:

- **Preset Themes**: 5 preset color schemes (Default, Ocean, Sunset, Forest, Lavender)
- **Custom Colors**: Color pickers for Primary, Secondary, and Accent colors
- **Persistence**: Theme preferences saved to localStorage
- **User-Friendly**: Simple interface with visual color pickers (no hex codes required)

**How to test**: Click the 🎨 button in the bottom-right corner to open the theme customizer.

## 📸 Gallery Content

The gallery features 50 cat photos showcasing:
- Playful moments
- Curious expressions
- Adorable poses
- Unique personalities

## 🔧 Technical Details

- **Framework**: Astro v5.15.8
- **TypeScript**: Strict mode enabled
- **Build Output**: Static HTML/CSS/JS
- **Bundle Size**: Minimal JavaScript (only for interactive features)
- **Performance**: Optimized with lazy loading and static generation

## 📝 Assignment Requirements Met

✅ Static site built with Astro  
✅ Meaningful use of components (Gallery, Navigation, ThemeToggle, ThemeCustomizer)  
✅ Reusable layouts (BaseLayout)  
✅ Multiple pages with consistent design  
✅ Beyond discussion demo in quality and content  
✅ View Transition API (Extra Credit)  
✅ Customizable themes (Extra Credit)  

## 🔗 Links

- **Repository URL**: [TO BE FILLED IN]
- **Deployment URL**: [TO BE FILLED IN]

## 👨‍💻 Author

Hajin Park - CSE 134B Fall 2025

## 📚 Resources

- [Astro Documentation](https://docs.astro.build)
- [Astro View Transitions Guide](https://docs.astro.build/en/guides/view-transitions/)
- [Cloudflare Pages Deployment](https://docs.astro.build/en/guides/deploy/cloudflare/)
