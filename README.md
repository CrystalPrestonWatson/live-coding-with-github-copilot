# Accessible Contact Form

A fully accessible, WCAG 2.1 Level AA compliant contact form built with React for freelance client inquiries.

## Features

### Form Fields
- **Name** (required) - Full name with autocomplete
- **Email** (required) - Email address with format validation
- **Phone** (optional) - Phone number with country code hint
- **Services Needed** (optional) - Multi-select checkboxes for:
  - Audits
  - Development
  - Policy
- **Availability** (required) - Date picker and time of day selection:
  - Date selector (prevents past dates)
  - Time options: Morning, Afternoon, Evening
- **Project Details** (required) - Textarea for project description

### Accessibility Features (WCAG 2.1 Level AA)

✅ **Color Contrast**: All text meets 4.5:1 minimum contrast ratio

✅ **Touch Targets**: All interactive elements are minimum 44×44px

✅ **Keyboard Navigation**: Full keyboard support with visible focus indicators

✅ **Screen Reader Support**:
- Proper ARIA labels and descriptions
- Required field indicators announced
- Error messages associated with fields
- Live region announcements for form submission

✅ **Error Handling**:
- Error summary at top of form with `role="alert"`
- Individual field error messages
- Clear, descriptive error text
- Errors announced to assistive technologies

✅ **Form Labels**: All form controls have associated labels

✅ **Semantic HTML**: Proper use of fieldset, legend, and form elements

## Quick Start

### Option 1: Open Directly
1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start testing!

### Option 2: Local Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx serve
```

Then navigate to `http://localhost:8000`

## Project Structure

```
.
├── index.html          # Main HTML file with React form component
├── style/
│   └── styles.css     # Accessible CSS styling
└── README.md          # This file
```

## How It Works

- **No Build Step Required**: Uses React via CDN (React 18)
- **Client-Side Only**: Form validation happens in the browser
- **No Backend**: Currently shows success message without submitting data
- **Vanilla JavaScript**: React code uses `React.createElement()` for compatibility

## Form Validation

- Name, email, project details, and availability (date + time) are required
- Email must be in valid format (user@domain.com)
- Date picker prevents selecting past dates
- Clear error messages indicate what's wrong
- Error summary appears at top when validation fails

## Customization

### Update Colors
Edit CSS variables in [`style/styles.css`](style/styles.css):

```css
:root {
  --bg: #f5f1e8;
  --card: #ffffff;
  --text: #1f1a17;
  --accent: #2f6d6a;
  /* ... */
}
```

### Add Backend Integration
Replace the `handleSubmit` success block in [`index.html`](index.html) with your API call:

```javascript
// Instead of setSubmitted(true);
fetch('/api/contact', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(values)
})
.then(response => response.json())
.then(data => {
  setSubmitted(true);
  setValues(initialState);
});
```

### Modify Form Fields
Edit the form structure in the `ContactForm` component within [`index.html`](index.html).

## Testing Accessibility

### Automated Testing
- [WAVE Browser Extension](https://wave.webaim.org/extension/)
- [axe DevTools](https://www.deque.com/axe/devtools/)
- Lighthouse in Chrome DevTools

### Manual Testing
- Tab through the form with keyboard only
- Test with screen reader (NVDA, JAWS, VoiceOver)
- Try submitting without filling required fields
- Verify focus indicators are visible
- Check color contrast with browser tools

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Modern mobile browsers

## License

MIT License - See [LICENSE](LICENSE) file for details

## Contributing

This is a demo/testing project. Feel free to fork and modify for your needs!

## Questions or Issues?

Open an issue in this repository or modify the form to suit your requirements.
