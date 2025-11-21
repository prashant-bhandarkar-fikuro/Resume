# Personal Resume Website

A modern, responsive personal resume website for Prashant Umanath Bhandarkar.

## Features

- Clean, professional design
- Fully responsive (mobile, tablet, desktop)
- Smooth scrolling navigation
- Animated sections on scroll
- Download resume button
- Contact links (email, LinkedIn, GitHub)

## Customization

### Update Your Information

1. **Personal Details**: Edit the `index.html` file:
   - Update name, title, and subtitle in the hero section
   - Add your email, LinkedIn, and GitHub links in the contact section

2. **Experience**: Add your work experience in the timeline section:
   ```html
   <div class="timeline-item">
       <div class="timeline-marker"></div>
       <div class="timeline-content">
           <h3>Job Title</h3>
           <p class="company">Company Name</p>
           <p class="period">Month Year - Present</p>
           <ul>
               <li>Achievement or responsibility</li>
           </ul>
       </div>
   </div>
   ```

3. **Skills**: Update the skills section with your technologies

4. **Education**: Add your educational background

5. **Colors**: Modify colors in `styles.css` by changing the CSS variables at the top:
   ```css
   :root {
       --primary-color: #2563eb;
       --secondary-color: #1e40af;
       /* ... */
   }
   ```

## How to Use

### Local Development

1. Open `index.html` in your web browser
2. Make changes to the files as needed
3. Refresh the browser to see updates

### Deployment Options

#### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload these files
3. Go to Settings > Pages
4. Select main branch as source
5. Your site will be live at `https://yourusername.github.io/repository-name`

#### Netlify (Free)
1. Sign up at netlify.com
2. Drag and drop the website folder
3. Get instant deployment with custom domain support

#### Vercel (Free)
1. Sign up at vercel.com
2. Import your project
3. Deploy with one click

## File Structure

```
website/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # JavaScript for interactivity
└── README.md       # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Personal use only.
