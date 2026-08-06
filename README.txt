RMP STORYBOARD MAKER — PWA v13

GITHUB PAGES DEPLOYMENT
1. Unzip this package.
2. Upload all contents, including the icons folder, to the root of a GitHub repository.
3. In GitHub: Settings > Pages > Deploy from a branch.
4. Select the branch and root folder, then save.
5. Open the HTTPS GitHub Pages address.

IPHONE INSTALLATION
1. Open the GitHub Pages address in Safari.
2. Tap Share.
3. Tap Add to Home Screen.
4. Launch RMP Storyboard from the Home Screen.

IPHONE IMAGE INPUT
- Take Photo opens the rear camera through the iPhone camera picker.
- Choose Photo opens the Photos / image picker.
- The app accepts standard image formats. If an HEIC image cannot be decoded, use a screenshot or set Camera > Formats > Most Compatible.

OFFLINE AND STORAGE
- The app shell works offline after the first successful visit.
- Saved storyboard projects use IndexedDB and remain on the same browser/device.
- Clearing Safari website data can remove locally saved storyboards.
- OCR uses Tesseract resources loaded online. After resources have been used once, the service worker attempts to cache them, but the first OCR run requires internet access.

MOBILE V13 IMPROVEMENTS
- No horizontal page movement or cropped text on iPhone.
- Preview scene cards stack image above information on mobile.
- Header actions are moved into a compact Menu bottom sheet.
- Workspace header only shows Preview/Edit on mobile; save/export remain in Menu.
- All forms, master-list cards, and scene controls fit within the phone width.
