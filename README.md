# Admin Dashboard

A professional admin dashboard built with CSS Grid as part of The Odin Project's Intermediate HTML and CSS course.

## Project Description

This project showcases a full-featured admin dashboard layout using CSS Grid as the primary layout tool. The dashboard includes a sidebar navigation, header with search functionality, and a main content area displaying projects, announcements, and trending items.

## Features

- **CSS Grid Layout** - Main layout using CSS Grid for precise positioning
- **Sidebar Navigation** - Fixed sidebar with logo, navigation links, and settings
- **Header Section** - Search bar, notifications, user info, and action buttons
- **Projects Grid** - Responsive project cards with auto-fit layout
- **Announcements Panel** - Important updates and notifications
- **Trending Section** - Popular users and projects
- **Material Design Icons** - Professional icon set throughout
- **Responsive Design** - Adapts to different screen sizes
- **Interactive Elements** - Hover effects and transitions

## Layout Structure

**Main Grid (3 sections):**
- Sidebar: Fixed 250px width, spans full height
- Header: Auto height, spans remaining width
- Main Content: Fills remaining space with nested grid

**Main Content Nested Grid:**
- Projects: Left column, spans 2 rows, auto-fit cards
- Announcements: Top right column
- Trending: Bottom right column

## Technologies Used

- HTML5
- CSS3 (Grid, Flexbox)
- Material Design Icons
- Google Fonts (Roboto)
- Pravatar (avatar images)

## Skills Demonstrated

**CSS Grid:**
- `grid-template-columns` and `grid-template-rows`
- Grid positioning with `grid-column` and `grid-row`
- Nested grids for complex layouts
- `repeat(auto-fit, minmax())` for responsive cards
- Grid gap for spacing

**Layout Techniques:**
- Three-section dashboard layout
- Fixed sidebar with flexible content area
- Multi-row spanning elements
- Responsive grid systems
- Card-based layouts

**CSS Features:**
- Flexbox for component layouts
- Hover effects and transitions
- Box shadows for depth
- Border radius for modern look
- CSS variables could be added for theming

## Color Palette

- Primary Blue: #1992d4
- Background Gray: #e2e8f0
- Accent Yellow: #f0b429
- Text Dark: #333
- Text Light: #666
- White: #ffffff

## Dashboard Sections

**Sidebar:**
- Dashboard logo and branding
- Main navigation (Home, Profile, Messages, History, Tasks, Communities)
- Secondary navigation (Settings, Support, Privacy)
- Hover effects on all navigation items

**Header:**
- Search bar with magnify icon
- Notification bell icon
- User avatar and name
- Three-line menu icon
- Greeting section with large avatar
- Action buttons (New, Upload, Share)

**Main Content:**
- 6 project cards with titles, descriptions, and action icons
- 3 announcements with titles and previews
- 4 trending items with avatars and project names

## Grid Implementation Details

**Container Grid:**
```css
display: grid;
grid-template-columns: 250px 1fr;
grid-template-rows: auto 1fr;
```

**Projects Auto-Fit:**
```css
grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
```

**Responsive Breakpoints:**
- 1200px: Stack announcements and trending below projects
- 768px: Single column layout with sidebar on top

## Interactive Features

- Navigation hover effects (background highlight)
- Icon hover effects (color change to blue)
- Button hover effects (darker blue background)
- Smooth transitions on all interactive elements
- Cursor pointer on clickable elements

## Future Enhancements

Potential additions:
- JavaScript for interactive functionality
- Dark mode toggle
- Collapsible sidebar
- Charts and graphs
- User settings modal
- Real data integration
- Notifications dropdown
- Mobile-optimized navigation
