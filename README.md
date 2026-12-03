# Smart QR Code Generator V1.1

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20QR%20Generator-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://avinashhatakar.github.io/smart-qr-generator/smart-qr-generator/)

**🌐 Live Website:** [Launch Smart QR Generator](https://avinashhatakar.github.io/smart-qr-generator/smart-qr-generator/)

![Version](https://img.shields.io/badge/Version-1.1-blue)
![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20PWA-green)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20Tablet%20%7C%20Desktop-orange)
![Offline](https://img.shields.io/badge/Offline-Supported-success)
![Hosting](https://img.shields.io/badge/Hosting-GitHub%20Pages-black)
![Cost](https://img.shields.io/badge/Cost-Free-brightgreen)

## About Smart QR Generator

Smart QR Generator is a free, modern, lightweight, responsive and privacy-focused web application designed to create customized QR codes directly in your browser.

Developed for individuals, students, professionals, businesses and digital marketing.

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
- Installable Progressive Web App (PWA)
- Offline QR generation
- Local browser processing
- No external CDN dependencies

## 📱 Supported QR Code Types

| QR Type | Description |
|---|---|
| Website URL | Open websites directly |
| Plain Text | Share text information |
| WhatsApp | Start WhatsApp conversations |
| Wi-Fi | Share wireless network credentials |
| Email | Open email applications |
| Phone | Make telephone calls |
| Contact / vCard | Share contact information |
| UPI Payment | Generate Indian UPI payment QR codes |

## 🌍 International Country Codes

- 245 country and territory options
- India (+91) selected by default
- Automatic country code insertion
- Remember last selected country
- International phone number format validation
- Support for + and 00 international prefixes
- Fully offline country code list
- WhatsApp, Phone and Contact QR support

### Example

Country: India (+91)

Mobile number: 7204040476

Generated WhatsApp URL:

https://wa.me/917204040476

Country selection does not require GPS or location permissions.

## 🎨 QR Customization

- Custom foreground colour
- Custom background colour
- Error correction levels: L, M, Q and H
- Multiple PNG resolution options
- PNG image export
- SVG vector export
- QR colour contrast validation

## 📱 Responsive Design

The application is designed for:

- Android smartphones
- iPhones
- Tablets
- Laptops
- Desktop computers

Features include touch-friendly controls, responsive dropdown menus, modern layouts and light/dark themes.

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
| GitHub Pages | Website hosting |

## 📂 Project Structure

```text
smart-qr-generator/
├── README.md
└── smart-qr-generator/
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

1. Download the repository.
2. Extract the downloaded ZIP.
3. Copy the inner smart-qr-generator application folder into:

```text
C:\xampp\htdocs\
```

4. Start Apache using XAMPP Control Panel.
5. Open:

```text
http://localhost/smart-qr-generator/
```

PHP and MySQL are not required.

## 🌐 GitHub Pages Deployment

| Configuration | Value |
|---|---|
| Hosting | GitHub Pages |
| Source | Deploy from a branch |
| Branch | main |
| Directory | /(root) |
| Protocol | HTTPS |
| Database | Not required |

**Application URL:**

https://avinashhatakar.github.io/smart-qr-generator/smart-qr-generator/

## 📲 Install as an Application

1. Open Smart QR Generator in a supported browser.
2. Allow the application to load completely.
3. Open the browser menu.
4. Select Install App or Add to Home Screen, when available.
5. Launch the application from your home screen.

Offline functionality becomes available after successful initial caching.

## 🔒 Security and Privacy

- Local browser-based QR generation
- No external QR generation API
- No required remote database
- No registration or login
- No stored QR payload history
- Input validation
- Local storage of user preferences
- HTTPS-compatible deployment
- No external CDN dependencies

QR codes are not encrypted. Anyone scanning a QR code can read its encoded information.

Always verify UPI payment details before completing a transaction.

## 🧪 Testing

Run automated tests using Node.js from the application directory:

```bash
node test.js
```

Check JavaScript syntax:

```bash
node --check app.js
node --check qr.js
node --check sw.js
```

Physical QR scanning, mobile browser compatibility and PWA installation require additional verification.

## ⚠️ Known Limitations

- Initial online loading is required for offline caching.
- Offline availability depends on browser cache retention.
- Country selection does not automatically detect location.
- Phone number validation does not verify whether a number exists.
- Domestic telephone prefixes must be handled correctly.
- Unicode interpretation may vary between scanners.
- Dynamic QR codes and live scan analytics are not supported.
- UPI QR codes provide payment instructions, not payment confirmation.

## 📋 Version History

| Version | Description |
|---|---|
| V1.0 | Initial QR Generator release |
| V1.1 | International country codes and automatic dialling code insertion |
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
- [ ] JPG and WebP export
- [ ] ZIP export
- [ ] Digital business cards
- [ ] Google Maps QR
- [ ] Google Review QR
- [ ] Social media QR codes
- [ ] QR history and favourites
- [ ] Marathi and Hindi languages
- [ ] QR readability verification
- [ ] Advanced security improvements

## 📜 License

The application includes a locally bundled QR encoding engine from qrcode-terminal, based on Kazuhiko Arase's QRCode library.

See LICENSE-QR.txt for third-party licensing information.

## 👨‍💻 Developer

**Swapnapurti Paints & Services**

- Website: https://swapnapurtipaints.in
- Email: support@swapnapurtipaints.in
- GitHub: https://github.com/avinashhatakar

## 🔗 Important Links

- [Live Application](https://avinashhatakar.github.io/smart-qr-generator/smart-qr-generator/)
- [Source Code](https://github.com/avinashhatakar/smart-qr-generator)
- [Report a Bug](https://github.com/avinashhatakar/smart-qr-generator/issues)
- [Project Wiki](https://github.com/avinashhatakar/smart-qr-generator/wiki)
- [Releases](https://github.com/avinashhatakar/smart-qr-generator/releases)
- [Smart Calculator](https://avinashhatakar.github.io/smart-calculator/smart-calculator-v2.2/)

## ⭐ Support the Project

If you find this application useful, consider giving the repository a star on GitHub.

---

**Smart QR Generator — Create. Scan. Connect.**

Fast • Free • Responsive • Offline • Privacy-focused

Developed by Swapnapurti Paints & Services.
