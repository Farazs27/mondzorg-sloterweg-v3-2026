# Logo Marquee Folders

This folder contains logos for the three marquee sections on the homepage.

## Folder Structure

```
marquee/
├── section1/    # Marquee after "Over Mondzorg Sloterweg" section
├── section2/    # Marquee after "Waar kunnen we u mee helpen?" section
└── section3/    # Marquee after "In de Media" section
```

## How to Add Logos

### For Each Section:

1. **Prepare your logos:**
   - Recommended format: PNG with transparent background
   - Recommended size: 400x200px (or similar aspect ratio)
   - Logos will be automatically resized and styled

2. **Name your files:**
   - `logo1.png`
   - `logo2.png`
   - `logo3.png`
   - `logo4.png`
   - `logo5.png`
   - `logo6.png`
   
   You can add more logos by following the same naming pattern (logo7.png, logo8.png, etc.)

3. **Place files in the appropriate folder:**
   - For the first marquee (after About section): `section1/`
   - For the second marquee (after Services section): `section2/`
   - For the third marquee (after Media section): `section3/`

## Example Logos to Use:

### Section 1 (After About): Partners & Certifications
- KNMT logo
- KRM logo
- NVM logo
- BIG register logo
- Invisalign logo
- Other dental associations

### Section 2 (After Services): Brands & Products
- Dental product brands
- Equipment manufacturers
- Technology partners
- Treatment brands

### Section 3 (After Media): Media & Publications
- RTL logo
- NRC logo
- NPO Radio 1 logo
- TikTok logo
- Instagram logo
- Other media outlets

## Features

- **Automatic scrolling:** Logos scroll continuously from right to left
- **Smooth animation:** 40-second loop for seamless viewing
- **Hover pause:** Animation pauses when you hover over a logo
- **Responsive:** Adapts to mobile, tablet, and desktop screens
- **Graceful fallback:** Missing logos are automatically hidden
- **Grayscale effect:** Logos appear in grayscale and color on hover

## Tips

- Use high-quality logos for best results
- Keep logos similar in size for visual consistency
- You can add more or fewer logos - the marquee will adjust automatically
- If you have fewer logos, you can duplicate the same logo files
- Test on different screen sizes to ensure logos look good

## Need Help?

If you need to adjust the marquee speed, spacing, or styling, edit the CSS in `css/style.css` under the `/* LOGO MARQUEE */` section.
