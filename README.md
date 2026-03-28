# SecureDoc
Document Tampering Detector

# Project Description
SecureDoc detects forgery in ID documents (licenses, passports, certificates)using edge
discontinuity and color inconsistency analysis.
Unique Feature:QR Code Integrity Analyzer – Detects tampered QRcodes by analyzing
boundary edges, pasting artifacts, and data mismatch between QRcontent and document text.
Pure OpenCV pipeline, 3-second processing, visual tamper heatmap.

# Technologies Used
OpenCV (Canny edges, contours), pyzbar (QR decode), NumPy, Pillow
Streamlit (web UI)
Total: 5 libraries, 170 lines

# Input
JPG/PNG ID document with QRcode (license, passport, certificate)

# Output
RED tamper zones + QR boundary highlights
"QR Status: TAMPERED | Data mismatch detected"
PDF verification report

# processing pipeline
1. Canny edges → Edge discontinuities (Unit II)
2. QR detection → Boundary analysis (Unit IV)
3. QR decode → Text matching (Unit III)
4. Color analysis → Paste marks (Unit I)
5. Tamper heatmap generation

# Web Interface
UPLOAD → ANALYZE →
├── Original + RED tamper heatmap
├── "QR compromised - 87% forgery confidence"
└── Download Report

# Topics
Color analysis 
Edge detection 
Region analysis 
Contour matching 
OpenCV pipeline
