# Hoeveel Weken (How Many Weeks)

A simple, single-page HTML calculator for date and week calculations.

## Project Overview

This project provides a clean, user-friendly interface to answer three common date-related questions:
1. How many weeks from today is a certain date?
2. Which date is it going to be X weeks from now?
3. If I want to start X weeks before a date, which date should I start?

## Original Request

**User Prompt:**
> I am trying to create a very simple app, it should a single HTML file with Javascript & CSS in the same file. The purpose of the app is just to help me figure out three questions: 1. How many weeks from today is a certain date? (the answer should bey be something like : X weeks and Y days)  2. Which date is it going to be X weeks from now? 3. If want to start X weeks before Date Y, which date should I start? all three can be one the same page, but should have their own inputs and output. keep it simple and clean.

## Features

### Calculator 1: Weeks from Today to a Date
- **Input:** A target date (date picker)
- **Output:** Displays the number of weeks and days from today to the selected date
- **Examples:**
  - Future date: "5 weeks and 3 days from today"
  - Past date: "2 weeks and 1 day ago"
  - Today: "The selected date is today!"

### Calculator 2: Date X Weeks from Now
- **Input:** Number of weeks (numeric input)
- **Output:** Shows the exact date that will be X weeks from today
- **Format:** Displays as "Monday, January 15, 2026 (5 weeks from now)"

### Calculator 3: Start Date X Weeks Before Target
- **Input:**
  - Number of weeks to count backward
  - Target end date (date picker)
- **Output:** Calculates and displays when you should start to be X weeks before your target date
- **Use Case:** Planning projects, training schedules, or any activity that needs to be completed X weeks before a deadline

## Technical Details

### File Structure
```
/home/user/hoeveelweken/
├── index.html          # Single HTML file containing all HTML, CSS, and JavaScript
└── README.md          # This documentation file
```

### Technology Stack
- **HTML5** - Semantic markup and structure
- **CSS3** - Embedded styles with modern features:
  - Flexbox for layout
  - Linear gradients for visual appeal
  - CSS transitions for smooth interactions
  - Responsive design with mobile support
- **Vanilla JavaScript** - No external libraries or frameworks
  - Date manipulation using native JavaScript Date API
  - Event handlers for user interactions
  - DOM manipulation for dynamic content updates

### Design Philosophy
- **Single File:** Everything (HTML, CSS, JavaScript) is in one file for maximum portability
- **No Dependencies:** No external libraries, frameworks, or CDN links required
- **Simple & Clean:** Minimalist interface with clear visual hierarchy
- **Responsive:** Works on desktop, tablet, and mobile devices
- **Modern UI:** Gradient backgrounds, rounded corners, smooth animations

### Color Scheme
- Primary gradient: Purple (#667eea to #764ba2)
- Background: White calculator cards
- Text: Dark gray (#333) for readability
- Borders: Light gray (#e0e0e0) with purple accent on focus (#667eea)

## Usage

1. Open `index.html` in any modern web browser
2. Choose the calculator you need
3. Fill in the required input fields
4. Click "Calculate" to see the result

### Browser Compatibility
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Any modern browser with HTML5 and ES6+ support

## Implementation Details

### Date Calculations

**Week Calculation Logic:**
- 1 week = 7 days
- Calculations use midnight (00:00:00) timestamps to avoid timezone issues
- Results show both weeks and remaining days (e.g., "5 weeks and 3 days")

**Formatting:**
- Dates displayed in long format: "Monday, January 15, 2026"
- Proper pluralization: "1 week" vs "2 weeks", "1 day" vs "2 days"

### JavaScript Functions

1. `calculateWeeksFromToday()` - Calculates the difference between today and a target date
2. `calculateDateFromNow()` - Adds X weeks to today's date
3. `calculateStartDate()` - Subtracts X weeks from a target date
4. `formatDate(date)` - Helper function for consistent date formatting

## Future Enhancements (Optional)

Potential features that could be added:
- Add business days calculation (excluding weekends)
- Export results to calendar
- Save favorite calculations
- Dark mode toggle
- Print-friendly version
- Share results via URL

## License

This is a simple utility project. Feel free to use and modify as needed.

## Repository

- **Branch:** `claude/date-weeks-calculator-l7LDK`
- **Initial Commit:** Added complete single-file date and weeks calculator app

## Changelog

### 2026-01-07 - Initial Release
- Created single HTML file with three date calculators
- Implemented clean, modern UI with gradient design
- Added responsive design for mobile compatibility
- Included comprehensive documentation
