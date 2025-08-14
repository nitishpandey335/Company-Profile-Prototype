# Wireframes and Mockups: Company Profile Page Redesign

## Design Process Overview

This document outlines the wireframe and mockup development process for the Company Profile Page redesign, focusing on improving usability, navigation, and task efficiency.

## Current State Analysis

### Existing Layout Issues
- Information scattered across multiple tabs
- No quick access to common actions
- Poor visual hierarchy
- Inefficient navigation patterns

## Wireframe Development

### 1. Information Architecture Wireframe

```
┌─────────────────────────────────────────────────────────────┐
│                    COMPANY PROFILE PAGE                     │
├─────────────────────────────────────────────────────────────┤
│ Company Name | Status | [Log Call] [Add Job] [Add Contact] │
├─────────────────────────────────────────────────────────────┤
│ [12] Active Jobs | [8] Contacts | [45] Candidates | [23]   │
│ Activities This Month                                       │
├─────────────────────────────────────────────────────────────┤
│ [Overview] [Contacts] [Jobs] [Candidates] [Activities]     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Main Content Area                                           │
│ - Recent Activity Feed                                      │
│ - Quick Actions Panel                                       │
│ - Key Metrics Summary                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2. Navigation Flow Wireframe

```
User Journey: Logging a Call
┌─────────────────────────────────────────────────────────────┐
│ 1. User lands on Overview tab                              │
│ 2. Sees "Log Call" button in header (always visible)       │
│ 3. Clicks "Log Call" → Opens quick form overlay            │
│ 4. Form pre-filled with company context                    │
│ 5. User completes form → Call logged, activity updated     │
└─────────────────────────────────────────────────────────────┘

User Journey: Adding a Job
┌─────────────────────────────────────────────────────────────┐
│ 1. User clicks "Add Job" from header or overview           │
│ 2. Opens streamlined job creation form                     │
│ 3. Smart defaults based on company profile                 │
│ 4. Form validation and auto-save                           │
│ 5. Job created, metrics updated, activity logged           │
└─────────────────────────────────────────────────────────────┘
```

## Detailed Mockups

### 1. Header Section Mockup

```
┌─────────────────────────────────────────────────────────────┐
│ TechCorp Solutions                    [Active]             │
│                                                             │
│ [📞 Log Call] [+ Add Job] [+ Add Contact]                  │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐           │
│ │   12    │ │    8    │ │   45    │ │   23    │           │
│ │ Active  │ │Contacts │ │Candidates│ │Activities│           │
│ │  Jobs   │ │         │ │         │ │This Month│           │
│ └─────────┘ └─────────┘ └─────────┘ └─────────┘           │
└─────────────────────────────────────────────────────────────┘
```

**Design Rationale:**
- Company name prominently displayed
- Status badge for quick identification
- Quick action buttons always accessible
- Key metrics in card format for easy scanning

### 2. Navigation Tabs Mockup

```
┌─────────────────────────────────────────────────────────────┐
│ [Overview] [Contacts] [Jobs] [Candidates] [Activities]     │
│    All        (8)      (12)     (45)        (23)          │
└─────────────────────────────────────────────────────────────┘
```

**Design Rationale:**
- Tab counts show content at a glance
- Active state clearly indicated
- Consistent spacing and typography
- Keyboard shortcuts (Ctrl+1, Ctrl+2, etc.)

### 3. Overview Tab Mockup

```
┌─────────────────────────────────────────────────────────────┐
│ Recent Activity                    Quick Actions            │
│ ┌─────────────────────────────┐ ┌─────────────────────────┐ │
│ │ 📞 Call logged with Sarah   │ │ [📞 Log Call]           │ │
│ │    Johnson - 2 hours ago    │ │ [💼 Add Job]            │ │
│ │                             │ │ [👤 Add Contact]        │ │
│ │ 💼 New job posted - Senior  │ │ [📊 View Reports]       │ │
│ │    Developer - 1 day ago    │ │                         │ │
│ │                             │ │                         │ │
│ │ 👤 Candidate submitted -    │ │                         │ │
│ │    John Smith - 2 days ago  │ │                         │ │
│ └─────────────────────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

**Design Rationale:**
- Two-column layout for efficient space usage
- Recent activity feed for context
- Quick actions panel for common tasks
- Visual icons for quick recognition

### 4. Contacts Tab Mockup

```
┌─────────────────────────────────────────────────────────────┐
│ Search: [________________] Filter: [All Roles ▼]           │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Sarah Johnson                    [📞] [✉️]              │ │
│ │ Hiring Manager                                         │ │
│ └─────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Mike Chen                        [📞] [✉️]              │ │
│ │ HR Director                                            │ │
│ └─────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Lisa Rodriguez                  [📞] [✉️]              │ │
│ │ Technical Lead                                         │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

**Design Rationale:**
- Search and filter at the top
- Contact cards with clear hierarchy
- Quick action buttons for each contact
- Consistent spacing and typography

### 5. Jobs Tab Mockup

```
┌─────────────────────────────────────────────────────────────┐
│ Search: [________________] Filter: [All Status ▼]          │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Senior Frontend Developer                    [Open]     │ │
│ │ Location: San Francisco, CA  Salary: $120k-$150k       │ │
│ │ Candidates: 8 submitted                                 │ │
│ │ [View Details] [Edit]                                   │ │
│ └─────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Product Manager                            [Open]       │ │
│ │ Location: Remote  Salary: $100k-$130k                  │ │
│ │ Candidates: 12 submitted                                │ │
│ │ [View Details] [Edit]                                   │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

**Design Rationale:**
- Job cards with clear information hierarchy
- Status badges for quick identification
- Key details prominently displayed
- Action buttons for each job

## Responsive Design Considerations

### Mobile Layout Wireframe

```
┌─────────────────────────────────────────────────────────────┐
│ TechCorp Solutions                                         │
│ [Active]                                                   │
│                                                             │
│ [📞 Log Call] [+ Add Job] [+ Add Contact]                  │
│                                                             │
│ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                           │
│ │ 12  │ │  8  │ │ 45  │ │ 23  │                           │
│ │Jobs │ │Cont │ │Cand │ │Act  │                           │
│ └─────┘ └─────┘ └─────┘ └─────┘                           │
│                                                             │
│ [Overview]                                                 │
│ [Contacts]                                                 │
│ [Jobs]                                                     │
│ [Candidates]                                               │
│ [Activities]                                               │
│                                                             │
│ Content Area (stacked layout)                              │
└─────────────────────────────────────────────────────────────┘
```

**Mobile Design Principles:**
- Stacked layout for better mobile experience
- Touch-friendly button sizes (44px minimum)
- Simplified navigation
- Optimized content for small screens

## Interactive Elements

### 1. Quick Action Buttons
- **Hover States**: Subtle color changes
- **Click Feedback**: Visual confirmation
- **Loading States**: Spinner for async actions
- **Success States**: Green checkmark confirmation

### 2. Tab Navigation
- **Active State**: Blue underline and background
- **Hover State**: Light background highlight
- **Keyboard Navigation**: Arrow keys and Enter
- **Accessibility**: ARIA labels and roles

### 3. Search and Filter
- **Auto-complete**: Smart suggestions
- **Real-time Filtering**: Instant results
- **Clear Filters**: Easy reset functionality
- **Search History**: Recent searches

## Accessibility Features

### 1. Keyboard Navigation
- Tab order follows visual hierarchy
- Escape key closes modals
- Enter key activates buttons
- Arrow keys navigate tabs

### 2. Screen Reader Support
- Semantic HTML structure
- ARIA labels for interactive elements
- Alt text for icons and images
- Proper heading hierarchy

### 3. Color and Contrast
- WCAG 2.1 AA compliance
- High contrast mode support
- Color-blind friendly design
- Clear visual indicators

## Performance Considerations

### 1. Loading States
- Skeleton screens for content loading
- Progressive loading of data
- Optimized images and icons
- Minimal JavaScript footprint

### 2. Caching Strategy
- Local storage for user preferences
- Service worker for offline functionality
- Efficient data fetching
- Smart preloading of likely content

## Implementation Guidelines

### 1. Component Structure
```html
<!-- Header Component -->
<div class="company-header">
  <div class="company-info">
    <h1 class="company-name">{{ company.name }}</h1>
    <span class="status-badge">{{ company.status }}</span>
  </div>
  <div class="quick-actions">
    <button class="btn btn-primary" onclick="logCall()">📞 Log Call</button>
    <button class="btn btn-secondary" onclick="addJob()">➕ Add Job</button>
    <button class="btn btn-secondary" onclick="addContact()">👤 Add Contact</button>
  </div>
</div>

<!-- Metrics Dashboard -->
<div class="metrics-dashboard">
  <div class="metric-card">
    <div class="metric-number">{{ activeJobs }}</div>
    <div class="metric-label">Active Jobs</div>
  </div>
  <!-- Additional metric cards -->
</div>

<!-- Tab Navigation -->
<div class="nav-tabs">
  <div class="nav-tab active" onclick="switchTab('overview')">
    Overview <span class="tab-count">All</span>
  </div>
  <!-- Additional tabs -->
</div>
```

### 2. CSS Architecture
```css
/* Design System Variables */
:root {
  --primary-color: #3b82f6;
  --secondary-color: #6b7280;
  --success-color: #10b981;
  --warning-color: #f59e0b;
  --error-color: #ef4444;
  --background-color: #f5f7fa;
  --card-background: #ffffff;
  --border-color: #e5e7eb;
  --text-primary: #1a1a1a;
  --text-secondary: #6b7280;
  
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;
  
  --border-radius: 8px;
  --border-radius-sm: 6px;
  --border-radius-lg: 12px;
}

/* Component Styles */
.company-header {
  background: var(--card-background);
  border-radius: var(--border-radius);
  padding: var(--spacing-lg);
  margin-bottom: var(--spacing-md);
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
```

## Conclusion

This wireframe and mockup document provides a comprehensive foundation for implementing the redesigned Company Profile Page. The design focuses on:

1. **Improved Information Hierarchy**: Critical information is prioritized and easily scannable
2. **Streamlined Navigation**: Reduced clicks and improved task flows
3. **Enhanced Usability**: Clear visual feedback and intuitive interactions
4. **Accessibility**: Full compliance with accessibility standards
5. **Responsive Design**: Optimized for all screen sizes

The implementation should follow the established design system patterns while incorporating these improvements to create a more efficient and user-friendly experience for recruiters.
