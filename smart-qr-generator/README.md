# Smart QR Code Generator V1.0

Responsive static web app with Website, Text, WhatsApp, Wi-Fi, Email, Phone, Contact (vCard) and Indian UPI QR types. Custom colours, error correction, PNG/SVG download, copy payload, light/dark theme and offline PWA. No server-side processing or external CDN.

## XAMPP
Extract the ZIP into `C:\xampp\htdocs\` so `smart-qr-generator/index.html` exists. Start Apache and visit http://localhost/smart-qr-generator/.

## GitHub Pages
Create a public repository named `smart-qr-generator`. Upload the contents of the project folder directly to the repository root. Settings > Pages > Deploy from a branch > main > /(root) > Save. The expected URL is https://avinashhatakar.github.io/smart-qr-generator/ if using that account and repository name. Deployment is not performed by this package.

## Offline / installation
Open once over HTTPS or localhost, wait for caching, then reload. Use the browser install menu or Install app button when available. Offline availability depends on browser cache retention. Local HTTP over a LAN IP generally does not support service workers. No QR payload history is stored; only theme preference is saved. QR content is readable by anyone who scans it. Verify all codes with a real scanner, especially payment and Wi-Fi codes. Unicode is encoded as UTF-8 bytes without ECI; scanner interpretation can vary. High correction levels may reduce capacity. PNG size is rounded up to a whole module multiple. UPI codes encode payment instructions, not payment confirmation.

## Tests
Run `node test.js` and `node --check app.js` / `node --check sw.js`. These test payload construction and matrix shape, not physical scanning or browser installation. QR engine vendored from qrcode-terminal (Kazuhiko Arase QRCode, MIT); see LICENSE-QR.txt.

## V1.1 country selector
WhatsApp, Phone and Contact support 245 country/territory choices offline. India is the default; last selection is remembered. Enter national significant digits (omit domestic trunk prefix); explicit + or 00 international input overrides the selection. Shared +1 plans require the area code. Format checks do not verify that a number exists.
