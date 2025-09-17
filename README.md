# Manchester United 2007/08 Squad Website - Complete Development Guide

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Installation & Setup](#installation--setup)
3. [Project Structure](#project-structure)
4. [Development Phases](#development-phases)
5. [Technical Implementation](#technical-implementation)
6. [Data Management](#data-management)
7. [Styling Architecture](#styling-architecture)
8. [Component Development](#component-development)
9. [Final Optimizations](#final-optimizations)

---

## 🎯 Project Overview

**Project Name:** Manchester United 2007/08 Squad Website  
**Technology Stack:** Astro.js, HTML, CSS, JavaScript  
**Purpose:** A responsive website showcasing the legendary Manchester United squad from the 2007/08 season that won both the Premier League and Champions League  
**Key Features:** Player profiles, detailed statistics, responsive design, modern UI/UX

---

## 🚀 Installation & Setup

### Step 1: Create New Astro Project

```bash
# Create new Astro project
npm create astro@latest manchester-united
cd manchester-united

# Install dependencies
npm install
```

### Step 2: Project Configuration

- **Framework:** Astro.js v5.13.7
- **Build Tool:** Vite (included with Astro)
- **Package Manager:** npm
- **Development Server:** `npm run dev`
- **Build Command:** `npm run build`

### Step 3: Initial Setup Files

```javascript
// package.json
{
  "name": "manchester-united",
  "type": "module",
  "version": "0.0.1",
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview"
  },
  "dependencies": {
    "astro": "^5.13.7"
  }
}

// astro.config.mjs
export default defineConfig({});
```

---

## 📁 Project Structure

### Final Directory Structure

```
manchester-united/
├── src/
│   ├── components/           # Reusable UI components
│   │   ├── PlayerCard.astro
│   │   ├── PlayerDetail.astro
│   │   ├── PlayerSection.astro
│   │   └── WelcomeCard.astro
│   ├── data/                # Static data files
│   │   └── manUnitedPlayers.js
│   ├── layouts/             # Page layout templates
│   │   ├── MainHead.astro
│   │   └── MainLayout.astro
│   ├── pages/               # Route pages
│   │   ├── index.astro
│   │   └── player/
│   │       └── [id].astro
│   └── styles/              # CSS files
│       ├── global.css
│       ├── index.css
│       ├── mainLayout.css
│       ├── player-detail.css
│       ├── playerCard.css
│       ├── PlayerDetail.css
│       ├── playerSection.css
│       └── welcome.css
├── public/                  # Static assets
│   └── images/
├── package.json
├── astro.config.mjs
└── tsconfig.json
```

---

## 🔄 Development Phases

### Phase 1: Foundation Setup

1. **Global CSS System** (`src/styles/global.css`)
   - CSS custom properties (variables)
   - Color palette (Manchester United colors)
   - Typography scale
   - Spacing system
   - Shadow and border radius utilities

```css
:root {
  --color-primary: #da020e; /* Manchester United Red */
  --color-primary-dark: #8b0000;
  --color-secondary: #ffe500; /* Manchester United Gold */
  --color-accent: #000000;
  --color-white: #ffffff;

  /* Typography Scale */
  --fs-xs: 0.75rem;
  --fs-sm: 0.875rem;
  --fs-md: 1rem;
  --fs-lg: 1.125rem;
  --fs-xl: 1.25rem;
  --fs-2xl: 1.5rem;
  --fs-3xl: 1.875rem;

  /* Spacing System */
  --space-2xs: 0.25rem;
  --space-xs: 0.5rem;
  --space-sm: 0.75rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;
  --space-2xl: 3rem;
  --space-3xl: 4rem;
}
```

2. **Layout System** (`src/layouts/`)
   - `MainHead.astro` - HTML head with meta tags
   - `MainLayout.astro` - Main page layout with header, navigation, footer

### Phase 2: Data Structure

1. **Player Data Structure** (`src/data/manUnitedPlayers.js`)
   - Organized by positions (goalkeepers, defenders, midfielders, forwards)
   - Comprehensive player information
   - Statistics structure for different competitions

```javascript
export const players = {
  goalkeepers: [
    {
      id: "edwin-van-der-sar",
      name: "Edwin van der Sar",
      position: "Goalkeeper",
      number: 1,
      age: 37,
      nationality: "Netherlands",
      height: "6'6\"",
      weight: "210 lbs",
      joined: "2005",
      contract: "2010",
      image: "/images/placeholder.svg",
      description: "Legendary Dutch goalkeeper...",
      stats: {
        league: { appearances: 29, starts: 29, ... },
        championsLeague: { appearances: 12, ... },
        faCup: { appearances: 3, ... }
      }
    }
  ],
  // ... other players
};
```

### Phase 3: Core Components

1. **PlayerCard Component** (`src/components/PlayerCard.astro`)

   - Compact player information display
   - Conditional statistics (goals/assists vs clean sheets)
   - Hover effects and animations

2. **PlayerSection Component** (`src/components/PlayerSection.astro`)

   - Section headers with player counts
   - Grid layout for player cards
   - Responsive design

3. **WelcomeCard Component** (`src/components/WelcomeCard.astro`)
   - Hero section with team branding
   - Animated background effects
   - Squad statistics overview

### Phase 4: Page Development

1. **Home Page** (`src/pages/index.astro`)

   - Squad overview with all player sections
   - About section with key features
   - Integration of all components

2. **Player Detail Pages** (`src/pages/player/[id].astro`)
   - Dynamic routing for individual players
   - Static site generation with `getStaticPaths`
   - Breadcrumb navigation

### Phase 5: Advanced Features

1. **PlayerDetail Component** (`src/components/PlayerDetail.astro`)
   - Comprehensive player profiles
   - Detailed statistics by competition
   - Responsive image placeholders
   - Back navigation

### Phase 6: Data Evolution

1. **Statistics Structure Update**
   - Changed from flat structure to nested competition structure
   - Added Champions League statistics
   - Implemented conditional rendering based on player position

```javascript
stats: {
  league: { appearances: 38, goals: 15, assists: 8, cleanSheets: 0 },
  championsLeague: { appearances: 12, goals: 8, assists: 1, cleanSheets: 0 },
  faCup: { appearances: 3, goals: 2, assists: 0, cleanSheets: 0 }
}
```

### Phase 7: Historical Data Migration

**What was built seventh:**

1. **2007/08 Squad Implementation**
   - Complete replacement of modern squad with 2007/08 legends
   - Accurate historical statistics
   - Updated competition names (Champions League instead of EFL Cup)
   - Squad numbering by position order

### Phase 8: CSS Architecture Optimization

**What was built eighth and final:**

1. **CSS Separation**
   - Extracted all inline styles to separate CSS files
   - Organized by component and page
   - Improved maintainability and performance

---

## 🛠 Technical Implementation

### Astro.js Features Used

1. **Static Site Generation (SSG)**

   ```javascript
   // Dynamic routing with static generation
   export async function getStaticPaths() {
     const allPlayers = [
       ...players.goalkeepers,
       ...players.defenders,
       ...players.midfielders,
       ...players.forwards,
     ];
     return allPlayers.map((player) => ({
       params: { id: player.id },
       props: { player },
     }));
   }
   ```

2. **Component Props**

   ```astro
   ---
   interface Props {
     player: {
       id: string;
       name: string;
       position: string;
       // ... other properties
     };
   }
   const { player } = Astro.props;
   ---
   ```

3. **Conditional Rendering**
   ```astro
   {player.position === 'Goalkeeper' || player.position === 'Defender' ? (
     <div class="stat-item">
       <span class="stat-number">{player.stats.league.cleanSheets}</span>
       <span class="stat-text">Clean Sheets</span>
     </div>
   ) : (
     <>
       <div class="stat-item">
         <span class="stat-number">{player.stats.league.goals}</span>
         <span class="stat-text">Goals</span>
       </div>
       <div class="stat-item">
         <span class="stat-number">{player.stats.league.assists}</span>
         <span class="stat-text">Assists</span>
       </div>
     </>
   )}
   ```

### Responsive Design Strategy

1. **Mobile-First Approach**

   ```css
   /* Base styles for mobile */
   .players-grid {
     display: grid;
     grid-template-columns: 1fr;
     gap: var(--space-md);
   }

   /* Tablet and up */
   @media (min-width: 768px) {
     .players-grid {
       grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
       gap: var(--space-lg);
     }
   }
   ```

2. **CSS Grid and Flexbox**
   - Grid for card layouts
   - Flexbox for component alignment
   - Responsive breakpoints at 768px and 480px

### Performance Optimizations

1. **Static Generation**

   - All pages pre-generated at build time
   - No client-side JavaScript for routing
   - Fast loading times

2. **CSS Organization**
   - Separate CSS files for better caching
   - CSS custom properties for consistent theming
   - Minimal CSS footprint

---

## 📊 Data Management

### Player Data Structure Evolution

**Phase 1: Basic Structure**

```javascript
{
  id: "player-id",
  name: "Player Name",
  position: "Position",
  stats: { /* basic stats */ }
}
```

**Phase 2: Enhanced Statistics**

```javascript
{
  stats: {
    league: { appearances, starts, substitutes, goals, assists, cleanSheets },
    championsLeague: { appearances, starts, substitutes, goals, assists, cleanSheets },
    faCup: { appearances, starts, substitutes, goals, assists, cleanSheets }
  }
}
```

**Phase 3: Historical Accuracy**

- Complete 2007/08 squad with accurate statistics
- Proper squad numbering by position
- Historical competition data

### Data Organization

1. **Position-Based Grouping**

   - Goalkeepers (1-3 players)
   - Defenders (6-12 players)
   - Midfielders (8-15 players)
   - Forwards (3-8 players)

2. **Statistics Categorization**
   - **League:** Premier League statistics
   - **Champions League:** European competition
   - **FA Cup:** Domestic cup competition

---

## 🎨 Styling Architecture

### CSS Architecture Evolution

**Phase 1: Inline Styles**

- All styles embedded in `.astro` files
- Quick development but poor maintainability

**Phase 2: Organized CSS Files**

- Separate `.css` files for each component/page
- Better organization and maintainability
- Improved caching and performance

### Design System

1. **Color Palette**

   ```css
   :root {
     --color-primary: #da020e;
     --color-primary-dark: #8b0000;
     --color-secondary: #ffe500;
     --color-accent: #000000;
     --color-white: #ffffff;
   }
   ```

2. **Typography Scale**

   - Consistent font sizes from `--fs-xs` to `--fs-4xl`
   - Line height variations for different content types
   - Font weights: 400 (normal), 500 (medium), 600 (semibold), 700 (bold), 800 (extrabold)

3. **Spacing System**

   - Consistent spacing from `--space-2xs` (0.25rem) to `--space-3xl` (4rem)
   - Used for margins, padding, and gaps

4. **Component Styling Patterns**

   ```css
   .component-name {
     /* Base styles */
     background: var(--color-surface);
     border-radius: var(--radius-xl);
     box-shadow: var(--shadow-md);

     /* Hover states */
     transition: var(--transition-all);
   }

   .component-name:hover {
     transform: translateY(-4px);
     box-shadow: var(--shadow-lg);
   }
   ```

---

## 🧩 Component Development

### Component Hierarchy

1. **Layout Components**

   - `MainLayout.astro` - Page wrapper with header/footer
   - `MainHead.astro` - HTML head management

2. **Page Components**

   - `WelcomeCard.astro` - Hero section
   - `PlayerSection.astro` - Position-based player groups

3. **Player Components**
   - `PlayerCard.astro` - Compact player preview
   - `PlayerDetail.astro` - Full player profile

### Component Communication

1. **Props-Based Data Flow**

   ```astro
   <!-- Parent passes data to child -->
   <PlayerSection title="Goalkeepers" players={players.goalkeepers} position="goalkeeper" />

   <!-- Child receives and uses data -->
   ---
   const { title, players, position } = Astro.props;
   ---
   ```

2. **Dynamic Routing**
   ```astro
   <!-- Static generation for all player pages -->
   export async function getStaticPaths() {
     return allPlayers.map((player) => ({
       params: { id: player.id },
       props: { player },
     }));
   }
   ```

---

## 🚀 Final Optimizations

### CSS Architecture Final State

**Separated CSS Files:**

- `global.css` - Design system and base styles
- `mainLayout.css` - Header, navigation, footer styles
- `index.css` - Home page specific styles
- `player-detail.css` - Player detail page styles
- `playerCard.css` - Player card component styles
- `PlayerDetail.css` - Player detail component styles
- `playerSection.css` - Player section component styles
- `welcome.css` - Welcome card component styles

### Performance Benefits

1. **Better Caching**

   - CSS files cached separately from HTML
   - Reduced bundle size per page

2. **Improved Maintainability**

   - Clear separation of concerns
   - Easier debugging and updates
   - Team collaboration friendly

3. **Code Organization**
   - Logical file structure
   - Consistent naming conventions
   - Easy to locate and modify styles

---

## 📈 Project Statistics

### File Count

- **Components:** 4 Astro components
- **Pages:** 2 pages (home + dynamic player pages)
- **Layouts:** 2 layout files
- **CSS Files:** 8 organized CSS files
- **Data Files:** 1 JavaScript data file

### Code Metrics

- **Total Lines of Code:** ~2,000 lines
- **HTML Structure:** ~750 lines (clean, semantic)
- **CSS Styling:** ~1,250 lines (organized, maintainable)
- **JavaScript Data:** ~1,300 lines (comprehensive player data)

### Performance Features

- **Static Site Generation:** All pages pre-built
- **Zero Client-Side JavaScript:** Fast loading
- **Responsive Design:** Mobile-first approach
- **Optimized CSS:** Separated, cached stylesheets

---

## 🎯 Key Learnings & Best Practices

### Development Process

1. **Start with Design System** - Establish CSS variables and base styles first
2. **Build Components Incrementally** - Start simple, add complexity gradually
3. **Data Structure Planning** - Plan data structure early, but be ready to evolve
4. **Mobile-First Design** - Always start with mobile and scale up
5. **Separate Concerns** - Keep HTML, CSS, and JavaScript organized separately

### Astro.js Specific

1. **Leverage Static Generation** - Use `getStaticPaths` for dynamic content
2. **Component Props** - Use TypeScript interfaces for better development experience
3. **CSS Import Strategy** - Import CSS files in components for better organization
4. **Build Optimization** - Astro automatically optimizes for production

### Project Management

1. **Iterative Development** - Build in phases, test frequently
2. **Documentation** - Keep track of changes and decisions
3. **Version Control** - Commit after each major phase
4. **Testing** - Test on different devices and screen sizes

---

This documentation provides a complete guide to understanding how the Manchester United 2007/08 Squad Website was built, from initial setup to final optimization. The project demonstrates modern web development practices using Astro.js, with a focus on performance, maintainability, and user experience.
