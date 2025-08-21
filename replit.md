# Student Name Matching Tool

## Overview

A complete client-side web application that helps teachers memorize student names through a photo-matching game. Built as a single-page application with vanilla HTML, CSS, and JavaScript, featuring drag-and-drop photo upload, name editing, and an interactive matching game with scoring.

## User Preferences

Preferred communication style: Simple, everyday language.
Interface preferences: Intuitive click interactions - drag/drop area should open file explorer when clicked.

## System Architecture

### Frontend Architecture
- **Single Page Application (SPA)**: Built with vanilla HTML, CSS, and JavaScript without any frontend frameworks
- **Enhanced Multi-Step Interface**: Features upload, name editing, review mode, game setup, gameplay, and results with progress tracking
- **Responsive Design**: Mobile-first approach with viewport meta tag and flexible layouts
- **Accessibility Features**: High contrast mode, keyboard shortcuts, screen reader support, and ARIA labels
- **Modern CSS**: Utilizes CSS Grid/Flexbox for layouts, CSS custom properties, and modern styling techniques

### Enhanced Game Features
- **Review Mode**: Interactive student gallery with keyboard/click navigation for pre-game study
- **Difficulty Levels**: Easy (2), Medium (3), Hard (4), Expert (6) multiple choice options
- **Game Modes**: Normal (each student once) and Focus Mode (repeat difficult students)
- **Progress Tracking**: Tracks correct/incorrect answers per student, shows mastered vs. difficult students
- **Keyboard Shortcuts**: Number keys (1-6) for answers, Space for next, R for restart, arrows for navigation
- **Accessibility**: High contrast mode, keyboard help display, screen reader support with ARIA labels

### UI/UX Design Patterns
- **Progressive Disclosure**: Multi-step workflow from upload → edit → review → settings → game → results
- **Privacy-First Design**: Prominent privacy notice indicates client-side only processing
- **Accessible Design**: Full keyboard navigation, screen reader support, and high contrast mode
- **Visual Hierarchy**: Clear typography scale and spacing system with progress indicators

### Styling Architecture
- **CSS-in-HTML**: All styles contained within the HTML file for simplicity
- **Component-based Styling**: Modular CSS classes for reusable UI components
- **Gradient Backgrounds**: Modern aesthetic with CSS gradients and shadow effects
- **Responsive Breakpoints**: Flexible layouts that adapt to different screen sizes

## External Dependencies

### None Detected
- **No Frontend Frameworks**: Pure vanilla JavaScript implementation
- **No CSS Frameworks**: Custom CSS without external libraries
- **No Build Tools**: Direct HTML/CSS/JS without compilation steps
- **No Package Managers**: No package.json or dependency management files

### Potential Future Dependencies
- **Data Storage**: May require database integration for persistent student data
- **Authentication**: Could benefit from user management system
- **File Processing**: Might need libraries for handling student data imports/exports