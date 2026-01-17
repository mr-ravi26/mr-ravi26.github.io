# Quick Customization Checklist

Use this checklist to personalize your portfolio website.

## ✅ Essential Updates

### 1. Personal Information (index.html)

- [ ] **Line 11**: Update meta description with your summary
- [ ] **Line 12**: Update meta keywords
- [ ] **Line 84**: Replace "Ravi B Tripathi" with your name
- [ ] **Line 86**: Update your title/role
- [ ] **Line 88**: Write your personal description
- [ ] **Line 96**: Update "Get In Touch" link if needed
- [ ] **Line 100**: Update "View My Work" link if needed

### 2. Social Media Links

Update all instances of these links:

- [ ] **GitHub**: Replace `https://github.com/mr-ravi26` with your GitHub URL
- [ ] **LinkedIn**: Replace `https://linkedin.com/in/ravi-tripathi` with your LinkedIn URL
- [ ] **Email**: Replace `ravi@example.com` with your email
- [ ] **Twitter**: Replace `https://twitter.com/ravitripathi` with your Twitter URL

Search for these in index.html and update:
- Lines 104-119 (Hero social links)
- Lines 497-512 (Contact section)
- Lines 530-551 (Footer social links)

### 3. Profile Photo

- [ ] Add your photo to `assets/` folder
- [ ] Name it `profile-photo.jpg` or `profile-photo.png`
- [ ] Recommended size: 400x400 pixels (square)

### 4. About Section (Lines 173-258)

- [ ] Update the "About Me" text to describe yourself
- [ ] Modify the three highlight items to match your strengths
- [ ] Update statistics:
  - Years of Experience
  - Projects Delivered
  - Team Members Led
  - Certifications

### 5. Skills Section (Lines 267-366)

Add or remove skills based on your expertise. Organized by categories:
- Cloud & Infrastructure
- DevOps & CI/CD
- Programming Languages
- Databases & Storage
- Architecture & Design
- Leadership & Soft Skills

### 6. Experience Section (Lines 375-466)

For each job:
- [ ] Update job title
- [ ] Update company name
- [ ] Update dates (format: "YYYY - Present" or "YYYY - YYYY")
- [ ] Write job description
- [ ] List 3-4 key achievements
- [ ] Update technology tags

**Add/Remove jobs** by copying/pasting the entire `timeline-item` div.

### 7. Projects Section (Lines 475-605)

For each project:
- [ ] Update project name
- [ ] Write project description
- [ ] Update technology tags
- [ ] Add project link (replace `#` with actual URL)
- [ ] Add GitHub repo link (replace `#` with actual URL)

### 8. Contact Information (Lines 614-710)

- [ ] Update email address (multiple places)
- [ ] Update LinkedIn URL
- [ ] Update GitHub URL
- [ ] Update location/availability status
- [ ] Verify all social links

### 9. Footer (Lines 719-770)

- [ ] Verify all links work
- [ ] Update copyright year if needed
- [ ] Update resume PDF link

## 🎨 Optional Styling Changes

### Change Colors (styles.css)

Edit lines 10-30 in `styles.css`:

```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #06b6d4;    /* Accent color */
    --accent-color: #f59e0b;       /* Highlight color */
}
```

Popular color schemes:
- **Blue/Purple**: `#6366f1` (current)
- **Teal/Cyan**: `#06b6d4`
- **Green**: `#10b981`
- **Orange**: `#f59e0b`
- **Pink**: `#ec4899`

### Change Fonts

In `index.html`, line 18-19, update the Google Fonts import:

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;600;700&display=swap" rel="stylesheet">
```

Then in `styles.css`, update:
```css
--font-primary: 'YourFont', sans-serif;
```

## 🚀 Before Going Live

- [ ] Test on desktop browser
- [ ] Test on mobile device
- [ ] Verify all links work
- [ ] Check all images load
- [ ] Test contact form
- [ ] Validate HTML: https://validator.w3.org/
- [ ] Test accessibility: https://wave.webaim.org/
- [ ] Check SEO: https://pagespeed.web.dev/
- [ ] Test on different browsers (Chrome, Firefox, Safari)
- [ ] Proofread all text content
- [ ] Update Resume.pdf with latest version

## 📱 Deployment Checklist

- [ ] Commit all changes to git
- [ ] Push to GitHub
- [ ] Enable GitHub Pages in repo settings
- [ ] Wait 2-3 minutes for deployment
- [ ] Visit your site: https://mr-ravi26.github.io
- [ ] Test the live site
- [ ] Share on LinkedIn, Twitter, etc.

## 🎯 Post-Launch

- [ ] Add Google Analytics (optional)
- [ ] Set up custom domain (optional)
- [ ] Submit to Google Search Console
- [ ] Share portfolio in your email signature
- [ ] Add portfolio link to LinkedIn profile
- [ ] Update resume with portfolio URL
- [ ] Request feedback from peers

## 💡 Tips

1. **Keep it updated**: Regular updates show you're active
2. **Real projects**: Use real project descriptions and links
3. **Professional photo**: Use a clear, professional headshot
4. **Proofread**: Check for typos and grammatical errors
5. **Mobile-first**: Most visitors will view on mobile
6. **Loading speed**: Optimize images (compress before uploading)
7. **Contact info**: Make it easy for people to reach you
8. **Call to action**: Clear next steps for visitors

## 🆘 Common Issues

**Profile image not showing?**
- Check file name matches exactly: `profile-photo.jpg`
- Check file is in `assets/` folder
- Try clearing browser cache

**Styling looks broken?**
- Verify `styles.css` is in root folder
- Check browser console for errors
- Try hard refresh (Cmd+Shift+R on Mac)

**Changes not showing on GitHub Pages?**
- Wait 2-3 minutes after pushing
- Clear browser cache
- Try incognito/private browsing mode

**Form not working?**
- The contact form shows a success message but doesn't send email
- To enable email, you'll need to integrate a backend service like:
  - FormSpree (https://formspree.io/)
  - Netlify Forms
  - EmailJS

---

**Need help?** Check the main README.md or open an issue on GitHub.
