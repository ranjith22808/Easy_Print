📄 Easy WhatsApp Print - Document Scanner & ID Card Printer
https://img.shields.io/badge/version-2.1.1-green
https://img.shields.io/badge/OpenCV.js-4.x-blue
https://img.shields.io/badge/PDF.js-2.16.105-orange
https://img.shields.io/badge/license-MIT-yellow

📋 Overview
Easy WhatsApp Print is a powerful browser-based document scanning and printing tool specifically designed for processing photos of IDs and documents received via WhatsApp. It transforms casual mobile photos into print-ready, properly formatted documents with professional scanning features.

https://screenshot-placeholder.png

✨ Key Features
🖼️ Document Processing
Perspective Correction - Drag 4 corner points to fix skewed documents

Crop Tool - Free crop, A4 preset, ID card preset

Real-time Adjustments - Live rotation, zoom, brightness, contrast, sharpness

Dual Scan Modes - B&W (Xerox style) and Color enhancement

📄 Multi-Format Support
Images - JPEG, PNG, GIF, BMP

PDF - Multi-page PDF support with page rendering

🪪 ID Card Specific Features
Vertical ID - 85.6mm × 54mm (portrait orientation)

Horizontal ID - 85.6mm × 54mm (landscape orientation)

Multiple Layouts - Single, Side by Side, Stacked, Grid (4)

Actual Size Printing - Prints at real-world dimensions (300 DPI)

🖨️ Print Management
Page Queue - Add multiple scanned sides

Dual-side ID Support - Front and back in one print

A4 Paper Support - Full document printing

Orientation Control - Portrait/Landscape paper selection

💾 Export Options
Save as PNG

Save as JPEG

Direct browser printing

🎯 Use Cases
📱 WhatsApp document photos to print-ready format

🪪 ID card scanning and printing (both sides)

📄 Document digitization and archiving

🏢 Office document processing

🏦 Bank/Government form processing

🚀 How to Use
Quick Start Guide
Load Document

Click "Upload File" and select an image or PDF

Toggle between Image/PDF mode as needed

Choose Tool Mode

Perspective - Drag green corner points to fix skewed documents

Crop - Select crop area (Free, A4, or ID Card preset)

Adjust Image

Rotate - Fine-tune orientation with live rotation

Zoom - Magnify for detailed work

Brightness/Contrast/Sharpness - Enhance quality

Apply Scan

B&W Scan - For Xerox-style output

Color Scan - Preserve/enhance original colors

Add to Queue (for multi-page documents)

Click "Add Current Side" after each scan

Upload back side and repeat

Print Layout

Select size (Vertical ID, Horizontal ID, or A4)

Choose layout (Single, Side by Side, Stacked, Grid)

Select paper orientation

Click "PRINT PAGE"

Save or Print

Save as PNG/JPG

Direct browser printing

🛠️ Technical Details
Built With
HTML5 Canvas - Image manipulation

OpenCV.js - Advanced image processing

PDF.js - PDF rendering

Vanilla JavaScript - No frameworks, pure performance

Key Algorithms
Perspective Correction
javascript
// Maps user-defined corner points to rectangle
let M = cv.getPerspectiveTransform(sourcePoints, destinationPoints);
cv.warpPerspective(src, dst, M, outputSize);
Document Enhancement
Adaptive thresholding for B&W mode

Brightness/contrast matrix transformation

Sharpness convolution kernel filtering

Print Size Calculation
300 DPI for actual-size printing

A4 dimensions: 2480 × 3508 pixels

ID card: 85.6mm × 54mm converted to pixels

📁 Project Structure
text
Easy-WhatsApp-Print/
├── index.html          # Main application
├── README.md           # This file
├── LICENSE             # MIT License
└── docs/               # Documentation
    └── screenshots/    # App screenshots
🔧 Browser Compatibility
Browser	Support
Chrome	✅ Full
Firefox	✅ Full
Edge	✅ Full
Safari	⚠️ Limited (OpenCV.js support varies)
📦 Dependencies
html
<!-- OpenCV.js for image processing -->
<script src="https://docs.opencv.org/4.x/opencv.js"></script>

<!-- PDF.js for PDF rendering -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js"></script>
🎨 UI Features
Dark Theme - Easy on the eyes

Responsive Layout - 3-panel design

Real-time Preview - Instant feedback

Visual Guides - Colored corner points

Queue Thumbnails - Visual page management

Status Bar - Operation feedback

📝 Version History
v2.1.1 (Current)
Top-center print positioning

Fixed vertical ID card printing

Enhanced layout options

v2.1.0
Separate vertical/horizontal ID options

Multiple layout choices (single, side, stack, grid)

Actual-size printing at 300 DPI

v2.0.0
Major print layout overhaul

Smart ID card orientation detection

Multiple ID card layouts

v1.9.x
Perspective correction fixes

PDF loading improvements

Filter slider enhancements

v1.0.0
Initial release

Basic scanning functionality

🚦 Known Limitations
OpenCV.js load time varies by connection

Safari has limited OpenCV.js support

Large PDFs may take time to render

Maximum canvas size limited by browser

🔜 Planned Features
Multiple PDF page selection

Batch processing

Custom paper sizes

Save/Load projects

Cloud storage integration

Mobile app version

💡 Tips & Tricks
For Best Results
Good Lighting - Ensure even illumination

Flat Surface - Place document on contrasting background

Corner Points - Place exactly at document corners

Check Orientation - Select correct ID orientation before printing

Preview Queue - Verify all sides before printing

Troubleshooting
Q: Scan not working?
A: Ensure OpenCV.js loads completely (check status bar)

Q: PDF not loading?
A: Verify PDF.js worker path is accessible

Q: Print size wrong?
A: Check ID orientation selection (vertical vs horizontal)

Q: Perspective points won't drag?
A: Ensure you're in "normal mode" (not scan mode)

🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

Fork the project

Create your feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

👨‍💻 Author
RK Pro Scanner Team

GitHub: @rkproscanner

Website: https://rkproscanner.com

🙏 Acknowledgments
OpenCV.js team for computer vision capabilities

PDF.js team for PDF rendering

All contributors and testers

WhatsApp for the inspiration

📞 Support
For support, email support@rkproscanner.com or open an issue on GitHub.

Made with ❤️ for easy document processing



