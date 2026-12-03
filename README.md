# Smart QR Code Generator V1.1

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20QR%20Generator-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)]([https://avinashhatakar.github.io/smart-qr-generator/](https://avinashhatakar.github.io/smart-qr-generator/smart-qr-generator/?utm_source=chatgpt.com))

**🌐 Live Website:** [Launch Smart QR Generator](https://avinashhatakar.github.io/smart-qr-generator/)

![Version](https://img.shields.io/badge/Version-1.1-blue)
![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20PWA-green)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20Tablet%20%7C%20Desktop-orange)
![Offline](https://img.shields.io/badge/Offline-Supported-success)
![Hosting](https://img.shields.io/badge/Hosting-GitHub%20Pages-black)
![Cost](https://img.shields.io/badge/Cost-Free-brightgreen)

## Advanced Responsive QR Code Generator

Smart QR Generator is a free, lightweight, responsive and privacy-focused web application for generating customized QR codes directly in the browser.

Designed for personal use, businesses, professionals, students and digital marketing.

No registration, database, paid API or external QR generation service is required.

## 🚀 Main Features

- Instant QR code generation
- International country code selector
- 245 country and territory options
- Automatic international dialling code insertion
- Custom QR foreground and background colours
- Multiple error correction levels
- High-resolution PNG download
- SVG vector download
- Copy QR content
- Light and dark themes
- Mobile, tablet and desktop compatibility
- Installable Progressive Web App
- Offline QR generation
- Local browser processing
- No external CDN dependencies

## 📱 Supported QR Code Types

| QR Type | Description |
|---|---|
| Website | Generate QR codes for website URLs |
| Text | Convert plain text into QR codes |
| WhatsApp | Open WhatsApp conversations |
| Wi-Fi | Share wireless network credentials |
| Email | Generate email contact QR codes |
| Phone | Generate telephone QR codes |
| Contact | Share contact details using vCard |
| UPI | Generate Indian UPI payment QR codes |

## 🌍 International Country Code Support

Version 1.1 introduces an offline country code selector for WhatsApp, Phone and Contact QR codes.

- 245 country and territory options
- India (+91) selected by default
- Automatic country code insertion
- Remember the last selected country
- Support for explicit international numbers
- Support for + and 00 international prefixes
- International number format validation
- Fully offline country code selection

### Example

Country: India (+91)

Mobile number: 7204040476

Generated WhatsApp URL:

https://wa.me/917204040476

Country selection does not require GPS or location permissions. Enter national significant digits without the domestic trunk prefix.

## 🎨 QR Customization

| Option | Availability |
|---|---|
| Foreground colour | Supported |
| Background colour | Supported |
| Error correction Low | Supported |
| Error correction Medium | Supported |
| Error correction Quartile | Supported |
| Error correction High | Supported |
| PNG resolution selection | Supported |
| PNG download | Supported |
| SVG download | Supported |

## 📱 Responsive User Interface

- Modern and user-friendly design
- Mobile-friendly layout
- Tablet-friendly layout
- Desktop compatibility
- Responsive dropdown selection
- Touch-friendly controls
- Light and dark themes
- Simple QR generation workflow

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Responsive interface |
| JavaScript | Application functionality |
| QRCode Library | Local QR encoding |
| LocalStorage | User preferences |
| Service Worker | Offline functionality |
| Web App Manifest | PWA installation |
| GitHub Pages | Static website hosting |

## 📂 Project Structure

```text
smart-qr-generator/
├── index.html
├── style.css
├── app.js
├── qr.js
├── manifest.json
├── sw.js
├── icon-192.png
├── icon-512.png
├── test.js
├── LICENSE-QR.txt
└── README.md
```

## 💻 XAMPP Installation

1. Download or clone the repository.
2. Extract the project files.
3. Copy the smart-qr-generator folder into:

```text
C:\xampp\htdocs\
```

4. Start Apache using XAMPP Control Panel.
5. Open the following URL:

```text
http://localhost/smart-qr-generator/
```

PHP and MySQL are not required.

## 🌐 GitHub Pages Deployment

1. Create a public repository named smart-qr-generator.
2. Upload all project files directly to the repository root.
3. Open repository Settings.
4. Select Pages.
5. Select Deploy from a branch.
6. Select main branch.
7. Select /(root).
8. Click Save.
9. Wait for successful deployment.

Expected website URL:

https://avinashhatakar.github.io/smart-qr-generator/

## 📲 Install as Mobile Application

1. Open Smart QR Generator in a supported browser.
2. Allow the application to finish loading and caching.
3. Open the browser menu.
4. Select Install App or Add to Home Screen, when available.
5. Launch the application from your home screen.

The application can generate QR codes offline after successful initial caching.

## 🔒 Security and Privacy

- QR generation takes place locally in the browser.
- No external QR generation API.
- No required remote database.
- No account registration.
- No stored QR payload history.
- Input format validation.
- Local storage of user preferences.
- HTTPS-compatible deployment.
- No external CDN dependencies.

QR codes are not encrypted. Anyone scanning a QR code can read its encoded information.

Always verify payment details before completing UPI transactions.

## 🧪 Software Testing

Run automated tests using Node.js:

```bash
node test.js
```

Check JavaScript syntax:

```bash
node --check app.js
node --check qr.js
node --check sw.js
```

Automated tests cover payload construction and QR matrix structure. Physical QR scanning, mobile compatibility and PWA installation require additional testing.

## ⚠️ Known Limitations

- Internet access is required for initial online loading and caching.
- Offline availability depends on browser cache retention.
- Country selection does not automatically detect the user's location.
- Phone number validation does not verify whether a number exists.
- Domestic telephone prefixes must be handled correctly by the user.
- Unicode interpretation may vary between QR scanners.
- Higher error correction levels may reduce QR data capacity.
- PNG dimensions may be rounded up to a whole QR module multiple.
- UPI QR codes contain payment instructions, not payment confirmation.
- Dynamic QR redirects and scan analytics are not currently supported.

## 📋 Version History

| Version | Description |
|---|---|
| V1.0 | Initial QR Generator release with eight QR types, customization, export and offline PWA |
| V1.1 | International country code selector and automatic dialling code formatting |
| V2.0 | Professional Edition — Planned |

## 🔮 Future Development Roadmap

- [ ] Advanced QR design styles
- [ ] Custom logo upload
- [ ] Gradient QR colours
- [ ] Rounded and dotted QR patterns
- [ ] Camera QR scanner
- [ ] Image-based QR scanner
- [ ] Bulk QR generation
- [ ] PDF export
- [ ] ZIP export
- [ ] Digital business cards
- [ ] QR history and favourites
- [ ] Marathi and Hindi language support
- [ ] Additional QR code types
- [ ] Advanced security and readability verification

## 📜 Third-Party License

The application includes a locally bundled QR encoding engine from qrcode-terminal, based on Kazuhiko Arase's QRCode library.

See LICENSE-QR.txt for third-party licensing information.

## 👨‍💻 Developer

**Swapnapurti Paints & Services**

- Website: https://swapnapurtipaints.in
- Email: support@swapnapurtipaints.in
- GitHub: https://github.com/avinashhatakar
- Repository: https://github.com/avinashhatakar/smart-qr-generator

## 🐞 Bug Reports and Feature Requests

[Report an Issue](https://github.com/avinashhatakar/smart-qr-generator/issues)

## ⭐ Support the Project

If you find this application useful, consider giving the repository a star on GitHub.

---

**Smart QR Generator — Create. Scan. Connect.**

Fast • Free • Responsive • Offline • Privacy-focused

Developed by Swapnapurti Paints & Services.
