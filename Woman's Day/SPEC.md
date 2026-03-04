# Women's Day Celebration Website - Specification

## Project Overview
- **Project Name**: Women's Day Celebration - RPP Infra Projects Limited
- **Type**: Corporate event website (single page)
- **Core Functionality**: Celebrate Women's Day with inspirational content, event schedule, and employee recognition
- **Target Users**: RPP Infra employees attending the Women's Day event

## UI/UX Specification

### Layout Structure
- **Single Page Application** with smooth scroll navigation
- **Sections**: Hero, Timeline, Heroines, Women of RPP, Quotes, Gallery, Appreciation, Footer
- **Max Content Width**: 1400px centered
- **Responsive Breakpoints**:
  - Mobile: < 768px
  - Tablet: 768px - 1024px
  - Desktop: > 1024px

### Visual Design

#### Color Palette
- **Primary**: #6B4C9A (Deep Purple)
- **Secondary**: #E91E8C (Pink/Magenta)
- **Accent**: #D4AF37 (Gold)
- **Background Light**: #FAF7FB (Soft Lavender White)
- **Background Dark**: #2D1B4E (Deep Purple)
- **Text Primary**: #1A1A2E (Near Black)
- **Text Secondary**: #5A5A7A (Muted Purple-Gray)
- **White**: #FFFFFF

#### Typography
- **Headings Font**: 'Playfair Display', serif (elegant, editorial)
- **Body Font**: 'Poppins', sans-serif (modern, clean)
- **Hero Title**: 72px desktop / 42px mobile, weight 700
- **Section Titles**: 48px desktop / 32px mobile, weight 600
- **Body Text**: 16px, weight 400, line-height 1.7
- **Quotes**: 24px italic

#### Spacing System
- **Section Padding**: 100px vertical desktop / 60px mobile
- **Component Gap**: 40px
- **Card Padding**: 32px
- **Border Radius**: 16px (cards), 50px (buttons)

#### Visual Effects
- **Glassmorphism**: backdrop-filter blur on cards
- **Shadows**: 0 20px 60px rgba(107, 76, 154, 0.15)
- **Gradients**: 
  - Hero: linear-gradient(135deg, #2D1B4E 0%, #6B4C9A 50%, #E91E8C 100%)
  - Accent buttons: linear-gradient(135deg, #E91E8C 0%, #D4AF37 100%)
- **Animations**: 
  - Fade-in-up on scroll (0.6s ease-out)
  - Staggered reveal for cards
  - Floating animation for decorative elements
  - Smooth hover transitions (0.3s)

### Components

#### Navigation
- Fixed top navigation bar
- Transparent on hero, solid on scroll
- Logo/Company name on left
- Navigation links on right (desktop) / hamburger menu (mobile)
- Smooth scroll to sections

#### Hero Section
- Full viewport height (100vh)
- Animated gradient background with floating shapes
- Centered content with title, subtitle, CTA button
- Scroll indicator at bottom

#### Timeline
- Vertical timeline with alternating left/right cards (desktop)
- Single column on mobile
- Animated line drawing on scroll
- Icon for each event

#### Heroine Cards
- 2x2 grid (desktop), single column (mobile)
- Circular image with border
- Glassmorphism card background
- Hover: scale up, glow effect

#### Women of RPP Grid
- 4-column grid (desktop), 2-column (tablet), 1-column (mobile)
- Square image containers with overlay
- Name and department below
- Appreciation text on hover

#### Quotes Carousel
- Auto-rotating quotes (5s interval)
- Manual navigation dots
- Fade transition between quotes

#### Gallery
- Masonry-style grid
- Click to open lightbox
- Close on click outside or X button

#### Appreciation Section
- Centered text block
- Elegant quote styling
- Decorative gold accents

#### Footer
- Dark background matching hero
- Centered content
- Gold accent for company name

## Functionality Specification

### Core Features
1. **Smooth Scrolling**: All navigation links scroll smoothly to sections
2. **Scroll Animations**: Elements animate in as they enter viewport
3. **Timeline Animation**: Line draws as user scrolls through timeline
4. **Quotes Rotation**: Auto-rotate through quotes with manual override
5. **Lightbox Gallery**: Click images to view full size
6. **Mobile Navigation**: Hamburger menu with slide-in panel
7. **Navbar State**: Transparent at top, solid on scroll

### User Interactions
- Click nav links → smooth scroll to section
- Hover cards → subtle lift and glow
- Click gallery image → open lightbox
- Click outside lightbox → close
- Scroll down → trigger animations

### Data Handling
- All content static (hardcoded)
- Images use placeholder services

### Edge Cases
- Images fail to load → show fallback background color
- JavaScript disabled → content still visible (progressive enhancement)

## Acceptance Criteria
1. ✅ Page loads without errors
2. ✅ All 8 sections are present and properly styled
3. ✅ Navigation scrolls smoothly to each section
4. ✅ Timeline displays all 7 events with icons
5. ✅ Heroine section shows 4 inspirational women
6. ✅ Women of RPP grid displays employee cards
7. ✅ Quotes rotate automatically
8. ✅ Gallery images open in lightbox
9. ✅ Responsive on mobile, tablet, desktop
10. ✅ Animations trigger on scroll
11. ✅ All hover effects work
12. ✅ Mobile navigation works correctly
