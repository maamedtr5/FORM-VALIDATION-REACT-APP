# Form Validation Project

A production-ready React form validation system with real-time validation, accessibility compliance, and reusable components.

## Features

- **Real-time validation**: Validates as users type with instant feedback
- **Reusable components**: `FormInput` wrapper and form components (Login, Register, Contact)
- **Multiple validators**: Email, password strength, phone, required fields, min-length, confirm password
- **Accessibility**: ARIA labels, error alerts, skip links, keyboard navigation, focus management
- **Password visibility toggle**: SVG-based show/hide button with aria-pressed support
- **Error management**: Touched field tracking, error announcements, success messages
- **Loading states**: Submit button disables during async operations
- **CSS modules**: Scoped styling to avoid conflicts
- **Production build**: Optimized bundle (66 KB gzipped)

## Project Structure

```
src/
├── components/
│   ├── FormInput.jsx           # Reusable input component with validation feedback
│   ├── LoginForm.jsx            # Login form example
│   ├── RegisterForm.jsx         # Registration form example
│   ├── ContactForm.jsx          # Contact form example
│   └── __tests__/
│       ├── FormInput.test.jsx   # FormInput password toggle tests
│       └── validation.test.js   # Validation function tests
├── styles/
│   ├── FormInput.module.css     # Input component styles
│   └── form.module.css          # Form layout and button styles
├── utils/
│   └── validation.js            # Validation functions
├── App.jsx                      # Main app with all forms
└── index.js                     # React entry point
```

## Quick Start

### Installation

```bash
cd my-app
npm install
```

### Development

```bash
npm start
```

Opens http://localhost:3000 with hot reload.

### Testing

```bash
npm test -- --watchAll=false
```

### Production Build

```bash
npm run build
```

Preview locally (Python):
```bash
py -3 -m http.server 5000 --directory build
```

Then open http://localhost:5000

## Validation Functions

| Validator | Rules |
|-----------|-------|
| `validateEmail` | Required; valid email format |
| `validatePassword` | Min 8 chars; 1 uppercase; 1 lowercase; 1 number |
| `validateRequired` | Field must not be empty |
| `validatePhoneNumber` | 10 digits (US format) |
| `validateMinLength` | Configurable minimum length |
| `validateConfirmPassword` | Must match password field |

## Accessibility

- ARIA attributes (aria-invalid, aria-describedby, aria-required, aria-pressed, aria-live)
- Error announcements with role="alert"
- Keyboard navigation and focus management
- Skip link for main content
- Focus-visible outlines
- Screen reader support for all inputs and buttons

## Deployment

### Netlify / Vercel
1. Push to GitHub
2. Connect repository
3. Build command: `npm run build`
4. Publish directory: `build`

### Static Host
1. Run `npm run build`
2. Upload `build/` contents to host
3. Configure to serve `index.html` for all routes

## Bundle Size

- **JavaScript**: 64 KB gzipped
- **CSS**: 1.23 KB gzipped
- **Total**: ~66 KB gzipped

## Browser Support

Chrome/Edge 90+, Firefox 88+, Safari 14+, Mobile browsers

## Components

### FormInput

Reusable input with validation feedback.

**Props:**
- `label`, `type`, `name`, `value`, `onChange`, `onBlur`, `error`, `touched`, `placeholder`
- `required` (boolean, default: false)
- `showToggle` (boolean, default: true for password fields)

### Forms

- **LoginForm**: Email + Password
- **RegisterForm**: Name, Email, Password, Confirm Password, Phone, Terms
- **ContactForm**: Name, Email, Phone, Message

## Testing

Tests included for:
- Password toggle functionality (FormInput.test.jsx)
- Validation functions (validation.test.js)

Run tests with:
```bash
npm test
```

## Future Enhancements

- Debounce validation
- Backend API integration
- Form persistence (localStorage)
- More validators (URL, credit card, etc.)
- Internationalization (i18n)
- Async validation (email uniqueness check)
- Storybook for component docs

## License

MIT

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
