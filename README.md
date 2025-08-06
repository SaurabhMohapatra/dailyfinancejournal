# Daily Finance Journal

A modern, responsive financial news and services website built with HTML, TailwindCSS, and Firebase.

## Features

- **Clean, Modern Design**: White background with clean typography optimized for reading
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile devices
- **Dynamic Blog**: Firebase-powered blog with real-time content updates
- **Category Filtering**: Filter blog posts by category (Market Analysis, Investment Tips, etc.)
- **Contact Form**: Interactive contact form with validation
- **SEO Optimized**: Meta tags and structured content for search engines

## Pages

1. **Homepage** (`index.html`) - Hero section, services preview, latest blog posts
2. **About** (`about.html`) - Company story, mission, and values
3. **Services** (`services.html`) - Detailed service offerings
4. **Blog** (`blog.html`) - Dynamic blog with Firebase integration
5. **Contact** (`contact.html`) - Contact information and form

## Tech Stack

- **Frontend**: HTML5, TailwindCSS (via CDN)
- **Backend**: Firebase Firestore (for blog content)
- **Fonts**: Inter (Google Fonts)
- **Icons**: Heroicons (SVG)
- **Deployment**: Vercel (recommended)

## Firebase Setup

The blog functionality requires Firebase Firestore. The configuration is already included in `blog.html`:

```javascript
const firebaseConfig = {
    apiKey: "AIzaSyBSutL5n97LKMi5HPa3r5E7wscke3AisrA",
    authDomain: "dailyfinancejournal-16eb9.firebaseapp.com",
    projectId: "dailyfinancejournal-16eb9",
    storageBucket: "dailyfinancejournal-16eb9.firebasestorage.app",
    messagingSenderId: "171488530088",
    appId: "1:171488530088:web:4f9444f38b818430ac3c9d",
    measurementId: "G-E37Y98JVPV"
};
```

### Firestore Collection Structure

Create a `posts` collection with documents containing:
- `title` (string)
- `content` (string)
- `author` (string)
- `slug` (string)
- `category` (string)
- `date` (timestamp)

## Local Development

1. Clone the repository
2. Open any HTML file in your browser
3. For blog functionality, ensure you have internet connection (Firebase CDN)

## Deployment

### Option 1: Vercel (Recommended)

1. Push your code to GitHub
2. Connect your GitHub repository to Vercel
3. Deploy automatically

### Option 2: GitHub Pages

1. Push to GitHub
2. Enable GitHub Pages in repository settings
3. Select main branch as source

### Option 3: Netlify

1. Drag and drop the folder to Netlify
2. Or connect your GitHub repository

## File Structure

```
dailyfinancejournal/
├── index.html          # Homepage
├── about.html          # About page
├── services.html       # Services page
├── blog.html          # Blog with Firebase integration
├── contact.html       # Contact page
├── README.md          # This file
└── DailyFinanceJournal_PRD.txt  # Original requirements
```

## Customization

### Colors
The site uses a blue color scheme. To change colors, update the TailwindCSS classes:
- Primary: `blue-600`
- Secondary: `gray-900`
- Accent: `indigo-50`

### Content
- Update text content in each HTML file
- Add blog posts through Firebase Console
- Modify contact information in `contact.html`

### Styling
All styling is done with TailwindCSS utility classes. No additional CSS files needed.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Optimized images and assets
- Minimal JavaScript
- CDN-based dependencies
- Fast loading times

## SEO Features

- Meta descriptions for each page
- Semantic HTML structure
- Open Graph tags (can be added)
- Clean URLs

## Future Enhancements

- [ ] Individual blog post pages
- [ ] Admin dashboard for blog management
- [ ] Newsletter subscription
- [ ] Dark mode toggle
- [ ] Search functionality
- [ ] Social media integration
- [ ] Analytics integration

## Support

For questions or issues, please refer to the original PRD document or contact the development team.

## License

This project is created for Daily Finance Journal. All rights reserved. 