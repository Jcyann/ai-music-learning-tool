# AI-Powered Music Learning Tool - Specification

## Project Overview
- **Project Name:** Old-Time Music Practice Companion
- **Type:** Single-page web application (HTML only)
- **Core Functionality:** AI-powered practice routine generator for old-time musicians with tune recommendations and practice timer
- **Target Users:** Old-time musicians (fiddle, banjo, guitar, mandolin) of all skill levels

## UI/UX Specification

### Layout Structure
- **Header:** Logo/title area with tagline
- **Hero Section:** Brief intro with call-to-action
- **Main Content:** Three-column grid on desktop, stacked on mobile
  - Left: AI Prompt Interface
  - Center: Generated Practice Routine
  - Right: Tune Recommender + Timer
- **Footer:** TuneVault.org link and credits

### Responsive Breakpoints
- Mobile: < 768px (single column, stacked)
- Tablet: 768px - 1024px (two columns)
- Desktop: > 1024px (three columns)

### Visual Design

#### Color Palette
- **Primary:** #8B4513 (saddle brown - wood tone)
- **Secondary:** #D2691E (chocolate - warm accent)
- **Background:** #FDF5E6 (old lace - aged paper)
- **Card Background:** #FAF0E6 (linen)
- **Text Primary:** #3D2914 (dark brown)
- **Text Secondary:** #6B4423 (medium brown)
- **Accent:** #B8860B (dark goldenrod)
- **Success:** #6B8E23 (olive drab)
- **Border:** #DEB887 (burlywood)

#### Typography
- **Heading Font:** "Playfair Display", serif
- **Body Font:** "Source Serif 4", serif
- **Monospace (timer):** "Courier Prime", monospace
- **Heading Sizes:** h1: 2.5rem, h2: 1.75rem, h3: 1.25rem
- **Body Size:** 1rem (16px)
- **Small Text:** 0.875rem

#### Spacing System
- Base unit: 8px
- Section padding: 24px
- Card padding: 20px
- Element gap: 16px
- Border radius: 8px

#### Visual Effects
- Subtle paper texture on background
- Card shadows: 0 4px 12px rgba(61, 41, 20, 0.15)
- Button hover: slight lift with shadow increase
- Smooth transitions: 0.3s ease
- Decorative border patterns (thin double lines)

### Components

#### 1. AI Prompt Interface
- Form with fields:
  - Instrument selector (dropdown): Fiddle, Banjo, Guitar, Mandolin, Other
  - Skill level (dropdown): Beginner, Intermediate, Advanced
  - Time available (dropdown): 15 min, 30 min, 45 min, 1 hour, 2 hours
  - Goals textarea (optional): "What do you want to achieve?"
- "Generate Practice Routine" button
- Loading state with spinner

#### 2. Preset Prompt Buttons
- Three buttons below form:
  - "Beginner fiddle in 30 days" (fills form with preset values)
  - "Learn a new tune" (focuses on learning goals)
  - "Improve timing" (focuses on rhythm goals)
- Buttons styled as secondary actions

#### 3. Practice Routine Display
- Card with header "Your Practice Routine"
- Generated content area with structured practice steps
- Each step numbered and timed
- Warm bordered container
- Empty state: "Enter your details and generate a routine"

#### 4. Tune Recommender
- Difficulty selector: Beginner, Intermediate, Advanced
- Key selector: G, D, A, E, C, F (common old-time keys)
- "Get Tune Suggestions" button
- Results area showing 3-4 recommended tunes with:
  - Tune name
  - Difficulty badge
  - Key
  - Brief description/notes
- Sample tune database (10-15 tunes)

#### 5. Practice Timer
- Large digital display (MM:SS)
- Preset buttons: 15, 30, 45, 60 minutes
- Custom input field
- Start/Pause/Reset buttons
- Visual progress ring or bar
- Audio-free (visual only)

#### 6. Footer
- "Powered by" text with TuneVault.org link
- External link opens in new tab
- Subtle styling

## Functionality Specification

### Core Features

#### AI Practice Routine Generator
- Takes form inputs and generates structured practice routine
- Includes:
  - Warm-up exercises (5-10 min)
  - Skill-specific drills
  - Tune practice
  - Cool-down/reflection
- Time distribution based on skill level and goals
- Outputs 4-8 structured steps

#### Preset Prompts
- **Beginner fiddle in 30 days:** Sets instrument=fiddle, skill=beginner, time=30min, fills goals with 30-day learning objectives
- **Learn a new tune:** Sets focus on learning unfamiliar tunes
- **Improve timing:** Sets focus on rhythm and metronome work

#### Tune Recommender
- Filters tune database by difficulty and key
- Returns 3-4 matching tunes
- Shows tune name, difficulty, key, and brief notes
- Tune database includes old-time standards:
  - Arkansas Traveler, Old Joe Clark, Cripple Creek, Big Scioty
  - Salt Creek, Forked Deer, Kitchen Girl, Redborne
  - New River Train, Whiskey Before Breakfast, etc.

#### Practice Timer
- Countdown timer with precision seconds
- Start/pause toggle
- Reset to selected duration
- Visual progress indicator
- Timer complete notification (visual flash)

### User Interactions
1. User selects instrument, skill level, time
2. Optional: enters specific goals
3. Clicks "Generate Practice Routine"
4. System displays personalized routine
5. User can use preset buttons to quick-fill form
6. User can browse tune recommendations
7. User can start practice timer for focused practice

### Edge Cases
- Empty form submission: Show validation message
- Timer running when generating: Continue timer
- Very short time (< 15 min): Adjust routine accordingly
- All fields optional except instrument

## Acceptance Criteria

### Visual Checkpoints
- [ ] Warm, old-time color scheme applied throughout
- [ ] Playfair Display font for headings, Source Serif 4 for body
- [ ] Cards have subtle shadows and rounded corners
- [ ] Responsive layout works on mobile (stacked)
- [ ] Buttons have hover states with subtle lift
- [ ] Footer contains TuneVault.org link

### Functional Checkpoints
- [ ] Form generates practice routine on submit
- [ ] All three preset buttons fill form correctly
- [ ] Tune recommender filters and displays tunes
- [ ] Timer counts down accurately
- [ ] Timer start/pause/reset works correctly
- [ ] All external links open in new tabs

### Code Quality
- [ ] Single HTML file
- [ ] No external dependencies except Google Fonts
- [ ] No JavaScript errors in console
- [ ] Semantic HTML structure
- [ ] CSS in internal style tag