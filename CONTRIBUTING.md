# Contributing Guide

## Using This Form for Testing

This contact form is designed to be a testing resource for:
- Accessibility testing and validation
- Form UX research
- Screen reader compatibility testing
- Keyboard navigation testing
- WCAG 2.1 compliance verification

## How to Use

1. **Clone or Fork**: Get your own copy of this repository
2. **Modify as Needed**: Customize fields, styling, or validation rules
3. **Test**: Use with your preferred accessibility testing tools
4. **Share Feedback**: Open issues if you find accessibility problems

## Testing Scenarios

### Keyboard Navigation
- [ ] Can you tab through all form fields in logical order?
- [ ] Are focus indicators clearly visible?
- [ ] Can you submit the form using Enter key?
- [ ] Can you select radio buttons and checkboxes with Space bar?

### Screen Reader Testing
- [ ] Are all labels announced correctly?
- [ ] Do required field indicators get announced?
- [ ] Are error messages read out when validation fails?
- [ ] Does the error summary announce via alert role?

### Visual Testing
- [ ] Do all text colors meet WCAG AA contrast ratios (4.5:1)?
- [ ] Are touch targets at least 44×44px?
- [ ] Are error messages visually distinct?
- [ ] Does the form work at 200% zoom?

### Form Validation
- [ ] Try submitting with empty required fields
- [ ] Enter invalid email format
- [ ] Select past date (should be prevented)
- [ ] Submit without selecting availability time

## Reporting Issues

If you find accessibility issues:

1. **Check WCAG 2.1 Level AA** criteria
2. **Test with multiple tools** (WAVE, axe, Lighthouse)
3. **Include browser/screen reader details**
4. **Describe steps to reproduce**
5. **Open an issue** with your findings

## Making Modifications

Feel free to:
- Add or remove form fields
- Change color schemes (maintain contrast ratios)
- Integrate with a backend API
- Convert to other frameworks (Vue, Angular, Svelte)
- Use as a starting point for your own forms

## Code Style

When modifying:
- Maintain semantic HTML structure
- Keep ARIA attributes accurate
- Test changes with accessibility tools
- Ensure keyboard navigation still works
- Verify screen reader announcements

## Questions?

Open an issue or discussion in this repository!
