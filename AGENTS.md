# UI/UX Design Guidelines

## Design Reference

Use `design/student-dashboard.png` as the main visual reference for the entire application.

All pages must follow the same design language.

## Design Style

- Modern university portal.
- Professional and clean interface.  
- Navy blue sidebar.
- White and light blue workspace.
- Blue primary buttons and highlights.
- Rounded cards with subtle shadows.
- Clean typography.
- Consistent spacing and alignment.
- Animated Dot Matrix decorations used subtly in backgrounds.
- Responsive design for desktop, tablet and mobile.

## Layout Rules

1. Use a consistent sidebar across logged-in user dashboards.
2. Use a consistent top navigation bar.
3. Keep the same colors, fonts, card styles and border radius.
4. Use reusable Vue components.
5. Use consistent icons.
6. Avoid unnecessary animations.
7. Make tables readable and responsive.
8. Use clear status badges for Pending, Approved and Rejected.

## Role-Based UI

### Student
- Dashboard
- My Classes
- Upload Document
- Documents
- Notifications
- Profile

### Teacher
- Dashboard
- My Classes
- Upload Document
- Assignment Approval
- Documents
- Notifications
- Profile

### Admin
- Dashboard
- User Management
- Academic Management
- Document Management
- Notifications
- Profile and Settings

### Guest
- Public Home
- Public Documents
- Login

## Important Instructions

- Do not create a completely different design for each page.
- Reuse the same dashboard layout and shared components.
- Only change sidebar navigation and page content according to the user's role.
- Do not redesign the reference image unnecessarily.
- Prioritize usability over decoration.
- Do not generate all pages at once.
- Build one page at a time and explain the implementation.