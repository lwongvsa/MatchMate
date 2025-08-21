# Student Name Matching Tool

## Overview

A complete client-side web application that helps teachers memorize student names through a photo-matching game. Built as a single-page application with vanilla HTML, CSS, and JavaScript, featuring drag-and-drop photo upload, name editing, and an interactive matching game with scoring.

## User Preferences

Preferred communication style: Simple, everyday language.
Interface preferences: Intuitive click interactions - drag/drop area should open file explorer when clicked.

## System Architecture

### Frontend Architecture
- **Single Page Application (SPA)**: Built with vanilla HTML, CSS, and JavaScript without any frontend frameworks
- **Step-based Interface**: Uses a multi-step wizard pattern with CSS classes to show/hide different sections
- **Responsive Design**: Mobile-first approach with viewport meta tag and flexible layouts
- **Modern CSS**: Utilizes CSS Grid/Flexbox for layouts, CSS custom properties, and modern styling techniques

### UI/UX Design Patterns
- **Progressive Disclosure**: Information and functionality revealed through steps to reduce cognitive load
- **Privacy-First Design**: Prominent privacy notice indicates data handling considerations
- **Accessible Design**: Semantic HTML structure and appropriate color contrast ratios
- **Visual Hierarchy**: Clear typography scale and spacing system for improved readability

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