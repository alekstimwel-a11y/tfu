# Group Chat Application - Design Guidelines

## Design Approach
**Reference-Based Approach** drawing from modern messaging platforms:
- Primary inspiration: **Slack** (clean hierarchy, professional feel)
- Secondary: **Discord** (user presence, channel organization)
- Tertiary: **Telegram** (message clarity, minimal interface)

**Key Principles:**
- Efficiency over decoration - every pixel serves communication
- Scannable message hierarchy with clear sender/timestamp organization
- Responsive single-column layout optimized for conversation flow
- Minimal distractions to maintain focus on real-time dialogue

---

## Core Design Elements

### A. Typography
- **Primary Font:** Inter or system-ui (via Google Fonts CDN)
- **Message Text:** text-sm (14px) - optimal for long-form reading
- **Usernames:** text-sm font-semibold
- **Timestamps:** text-xs (12px) text-gray-500
- **Channel Names:** text-base font-medium
- **Page Headings:** text-lg font-semibold

### B. Layout System
**Spacing Units:** Tailwind units of **2, 3, 4, 6, 8** (e.g., p-4, mb-3, gap-2)
- Message padding: p-3
- Component gaps: gap-4
- Section spacing: p-6
- Tight groupings: gap-2

**Structure:**
- Three-column desktop layout: Sidebar (240px) | Channel List (280px) | Main Chat (flex-1)
- Mobile: Single column with drawer navigation
- Fixed header with channel name and user count
- Sticky input field at bottom
- Scrollable message area between

### C. Component Library

**Navigation & Structure:**
- Persistent left sidebar with room list
- Active room highlighting with subtle background
- Channel headers with participant count
- Collapsible user list (right side, desktop only)

**Chat Components:**
- Message bubbles: Minimal with sender name above, timestamp inline
- Own messages: Align right with subtle background differentiation
- Others' messages: Align left
- System messages: Centered, italic, subdued
- Typing indicator: Animated dots with "User is typing..." text
- Unread message divider line with "New Messages" label

**Forms & Inputs:**
- Message input: Full-width with rounded corners, border-2
- Send button: Icon-only (paper plane/send arrow from Heroicons)
- Username modal: Centered card with input and submit button
- Room creation: Inline input that expands on focus

**Interactive Elements:**
- User avatars: Circular, 32px with initials, generated colors
- Online status: 8px green dot overlay on avatars
- Scroll-to-bottom button (appears when not at latest message)
- Message timestamps: Hidden until hover on desktop

**Data Display:**
- Active users list: Stacked avatars with names
- Room list: Name + last message preview + unread count badge
- Message grouping: Same sender within 2 minutes = compact view

### D. Responsive Behavior
- **Desktop (1024px+):** Three-column layout with all panels visible
- **Tablet (768px-1023px):** Two-column, toggle sidebar
- **Mobile (<768px):** Single column, hamburger menu for rooms

### E. Animations
**Minimal, purposeful only:**
- New message: Subtle slide-in from bottom (100ms)
- Typing indicator: Pulsing dots animation
- Scroll behavior: Smooth auto-scroll to new messages
- NO hover animations, NO transitions on buttons

---

## Images
**No hero images required.** This is a utility-focused application.

**Avatar Generation:**
- Use initials with algorithmic background colors (hash username to color palette)
- No uploaded images in MVP
- Default placeholder: User icon from Heroicons

---

## Icons
**Library:** Heroicons (via CDN)
- Send: paper-airplane
- Users: users
- Settings: cog-6-tooth  
- Menu (mobile): bars-3
- Create room: plus-circle
- Leave room: arrow-right-on-rectangle

---

## Accessibility
- Message input always accessible via keyboard
- Focus management on modal open/close
- Proper ARIA labels for icon buttons
- Color contrast meets WCAG AA for all text
- Keyboard navigation through room list

---

## Critical UX Patterns
- Auto-focus message input on room join
- Auto-scroll to latest message on new message
- Preserve scroll position when viewing history
- Clear visual separation between conversation days
- Username persistency via localStorage
- Real-time message delivery with optimistic UI updates