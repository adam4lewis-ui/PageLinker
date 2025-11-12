# Design Guidelines - Argos Application Form

## Design Status
The visual design is **already complete** in the provided HTML files. The following guidelines document the existing design to maintain consistency.

## Design Approach
Reference-based approach following Argos brand guidelines with a clean, utilitarian form design focused on clarity and ease of completion.

## Core Design Elements

### Typography
- **Font Family**: Barlow (via Google Fonts)
- **Weights**: 400 (regular), 600 (semi-bold), 700 (bold for buttons)
- **Heading Sizes**: 28px (h1), 22px (section titles)
- **Body Text**: 16px for labels and inputs, 14px for optional labels

### Color Palette
- **Primary Green**: #008542 (buttons, borders, focus states)
- **Primary Hover**: #045228 (button hover)
- **Text**: #333 (headings/labels), #404040 (inputs), #8c8c8c (optional text)
- **Borders**: #737373 (inputs), #008542 (focus)
- **Background**: #f5f5f5 (page), #fff (containers), #e8e8e8 (card prefix)

### Layout System
- **Container**: max-width 800px, centered
- **Spacing Units**: 10px, 15px, 20px, 25px, 30px
- **Form Container**: 30px padding, 3px border-radius
- **Form Groups**: 25px margin-bottom

### Component Library

**Header**
- Full-width white background with 20px padding
- 3px solid green bottom border
- Centered "Argos Application" title

**Form Inputs**
- Full-width with 12px vertical, 15px horizontal padding
- 1px solid border (#737373), 2px border-radius
- Green border on focus (#008542)
- 16px font size for readability

**Date Selectors**
- Flexbox layout with 10px gap
- Equal flex distribution for day/month/year dropdowns

**Card Number Input**
- "6335" prefix in gray box (80px wide)
- Main input with flex: 1

**Primary Button**
- Full-width, green background (#008542)
- 14px vertical, 30px horizontal padding
- Bold text (700 weight), 3px border-radius
- Darker green hover state (#045228)

**Responsive Behavior**
- Mobile (≤600px): Stack date selectors vertically

### Form Validation
- Required fields marked with HTML5 required attribute
- Optional fields labeled with "(Optional)" in gray
- Email validation via input type="email"
- Number inputs with min/max constraints

## Navigation Flow
- Page 1 (index.html): "About You" → Continue button
- Page 2 (page2.html): "Finance Details" → Submit Application button → Redirect to www.argos.co.uk

## Data Security
- Session-based data persistence between pages
- Input sanitization on server side
- File-based storage for submissions (data.txt)