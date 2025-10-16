# Design Guidelines - CRUD API Dashboard

## Design Approach
**Selected Approach:** Design System - Material Design  
**Justification:** Developer tool requiring clarity, efficiency, and data-dense displays. Focus on usability over aesthetic experimentation.

**Key Design Principles:**
- Clarity and readability for technical data (JSON responses, IDs, timestamps)
- Efficient workflow for testing API endpoints
- Clear feedback for API operations (success, errors, loading states)
- Professional developer-tool aesthetic

---

## Core Design Elements

### A. Color Palette

**Dark Mode Primary:**
- Background: 222 14% 12%
- Surface: 222 14% 16%
- Surface Elevated: 222 14% 20%
- Primary: 217 91% 60%
- Success: 142 76% 45%
- Error: 0 84% 60%
- Warning: 38 92% 50%

**Light Mode Primary:**
- Background: 0 0% 98%
- Surface: 0 0% 100%
- Primary: 217 91% 50%
- Text: 222 47% 11%

**Functional Colors:**
- HTTP GET: 142 76% 45%
- HTTP POST: 217 91% 60%
- HTTP PUT: 38 92% 50%
- HTTP DELETE: 0 84% 60%

### B. Typography
- **Primary Font:** Inter (Google Fonts)
- **Code Font:** JetBrains Mono (Google Fonts)
- **Headings:** font-semibold, tracking-tight
- **Body:** font-normal, leading-relaxed
- **Code Blocks:** font-mono, text-sm

### C. Layout System
**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, 16  
**Grid:** Container max-w-7xl with px-4 md:px-6 lg:px-8

### D. Component Library

**Dashboard Layout:**
- Sidebar navigation (fixed, w-64) with endpoint list
- Main content area (flexible) with testing interface
- Top bar with app title and API status indicator

**API Endpoint Cards:**
- Method badge (colored by HTTP verb)
- Endpoint path in monospace font
- Description text
- "Test" button to open testing panel

**Request Form:**
- Input fields with labels and placeholder text
- JSON editor textarea (monospace, syntax-aware styling)
- Clear visual hierarchy for required vs optional fields
- Submit button with loading state

**Response Display:**
- Status code badge (colored: green for 2xx, yellow for 4xx, red for 5xx)
- JSON response in formatted, syntax-highlighted code block
- Response time and timestamp
- Copy button for response data

**Data Table:**
- Striped rows for better readability
- Sortable column headers
- Action buttons (Edit, Delete) in last column
- Hover states on rows
- Empty state with helpful message

**Navigation:**
- Vertical sidebar with grouped endpoints
- Active state highlighting
- Collapsible sections for endpoint categories
- Quick search/filter input

**Forms:**
- Consistent input styling with focus states
- Inline validation messages
- Clear error states with red borders
- Success confirmation toasts

**Buttons:**
- Primary: Filled with primary color
- Secondary: Outline with border
- Danger: Red for delete actions
- Icon buttons for actions (edit, delete, copy)

**Modals/Overlays:**
- Backdrop with subtle blur
- Centered modal with shadow
- Close button in top-right
- Footer with action buttons aligned right

### E. Status Indicators
- API connection status dot (green/red) in header
- Loading spinners for async operations
- Toast notifications for operation feedback
- Badge counters for total records

---

## Images
**No hero image required** - This is a utility dashboard focused on functionality. Use icon-based illustrations for empty states (e.g., empty table state with simple icon and text).