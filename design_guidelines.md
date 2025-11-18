# Lixnet Sales Agent Onboarding System - Design Guidelines

## Design Approach
**System-Based Approach** inspired by Linear, Stripe Dashboard, and Notion's organizational clarity. This utility-focused business application prioritizes efficiency, data clarity, and professional credibility over visual experimentation.

**Core Principles:**
- Functional clarity over decorative elements
- Information hierarchy through typography and spacing
- Professional credibility for B2B context
- Efficient workflows for repetitive tasks

---

## Typography System

**Font Stack:**
- Primary: Inter (headings, UI elements, data)
- Secondary: System UI fonts for body text

**Hierarchy:**
- Page Titles: text-3xl font-semibold
- Section Headings: text-xl font-semibold
- Card Headers: text-lg font-medium
- Body Text: text-base font-normal
- Labels: text-sm font-medium uppercase tracking-wide
- Helper Text: text-sm text-gray-600
- Data Values: text-base font-medium (for numbers/stats)
- Table Headers: text-xs font-semibold uppercase tracking-wider

---

## Layout System

**Spacing Primitives:** Use Tailwind units of 3, 4, 6, 8, 12, 16
- Component padding: p-6, p-8
- Section spacing: space-y-6, space-y-8
- Card gaps: gap-6
- Form field spacing: space-y-4
- Tight groupings: space-y-3

**Container Strategy:**
- Dashboard layouts: max-w-7xl mx-auto px-6
- Forms: max-w-2xl mx-auto
- Full-width tables: w-full with responsive scroll
- Sidebar navigation: Fixed 256px width

**Grid Patterns:**
- Stats/Metrics: grid-cols-1 md:grid-cols-3 gap-6
- Agent Cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Form Layouts: Single column with clear field groupings

---

## Component Library

### Navigation
**Top Navigation Bar:**
- Fixed position with subtle border-bottom
- Logo left, user menu right
- Role indicator badge next to username
- Height: h-16

**Sidebar Navigation (Admin/Dashboard):**
- Icon + label pattern
- Active state with subtle background
- Collapsible on mobile
- Organized by role permissions

### Dashboard Components
**Stat Cards (Commission, Sales, Tier):**
- Large number display with label below
- Trend indicators (arrows/percentages)
- Icon in top-right corner
- Consistent card height: min-h-32

**Progress Indicators (Tier Status):**
- Horizontal bar showing quarterly progress
- Milestone markers at tier thresholds
- Current position indicator
- Amount to next tier displayed

**Recent Activity Feed:**
- Timeline-style with date separators
- Action type icons
- Concise descriptions
- Link to detailed view

### Forms
**Multi-Step Application:**
- Progress stepper at top showing 4 steps
- Step numbers with connecting lines
- Single step visible at a time
- Previous/Next/Submit actions at bottom

**Input Fields:**
- Consistent height: h-12
- Clear labels above fields
- Helper text below when needed
- Error states with red border + message
- Required field indicators (asterisk)

**File Upload Areas:**
- Dashed border drop zones
- Upload icon + instruction text
- Preview thumbnails after upload
- Remove/replace actions

### Data Display
**Tables (Agent List, Commission History):**
- Alternating row backgrounds for readability
- Sticky header on scroll
- Sort indicators on columns
- Action buttons in right column
- Responsive: stack on mobile

**Status Badges:**
- Pending: rounded-full px-3 py-1 text-xs
- Approved: Similar styling with success treatment
- Rejected: Similar styling with error treatment
- Paid: Similar styling with neutral treatment

### Quotation Interface
**Product Selection:**
- Checkbox grid of products
- Product name, description, price per item
- Clear pricing hierarchy
- Quantity selectors

**Quotation Preview:**
- Professional document layout
- Company header with branding
- Itemized table with VAT calculation
- Terms section at bottom
- Print/Download/Email actions

### Document Verification
**ID Upload Interface:**
- Side-by-side front/back upload
- Clear labeling (Government ID Front/Back)
- Camera and file upload options
- Preview before submission

**Agent Verification Display (Public):**
- Centered card layout max-w-md
- Profile photo (rounded-full w-32 h-32)
- Agent details in clear hierarchy
- Verification status badge
- University logo/name

### Feedback System
- Category selection dropdown
- Textarea with character count
- Optional attachment upload
- Status tracking table

---

## Page Layouts

### Landing/Login Page
Single centered card (max-w-md) with:
- Lixnet logo
- Login form
- Role selection if applicable
- Link to registration

### Dashboard (Agent)
Three-column stat cards showing:
- Total Commission Earned
- Current Tier Status
- This Quarter Sales

Below stats:
- Tier progress bar
- Recent quotations table
- Quick action buttons

### Dashboard (Admin)
Grid layout with:
- Pending applications count
- Total active agents
- Commission payouts pending
- Agent performance chart
- Recent applications table

### Application Form
Centered max-w-2xl with:
- Progress stepper
- Form step content
- Action buttons at bottom
- Save draft capability

### Quotation Generator
Split layout:
- Left: Product selection + customer details
- Right: Live preview of quotation
- Mobile: stacked with toggle

---

## Animations
Minimal, functional only:
- Fade transitions between form steps
- Smooth table row highlights on hover
- Loading spinners for async operations
- No decorative animations

---

## Images
**Profile Photos:** Required for agent cards and verification - circular crops, consistent sizing
**University Logos:** Small icons next to university names
**Document Scans:** Government ID uploads displayed in verification interface
**Company Logo:** Admin-uploadable, displayed in quotation headers and app header

No hero images needed - this is a business application dashboard focused on data and workflows.