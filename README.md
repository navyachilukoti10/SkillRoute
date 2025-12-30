# SkillRoute AI - Landing Page

Data-driven career guidance for future-ready professionals

## Setup Instructions

1. Create a virtual environment:
```bash
python3 -m venv venv
```

2. Activate the virtual environment:
```bash
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the Flask application:
```bash
python app.py
```

5. Open your browser and navigate to:
```
http://localhost:5000
```

## Project Structure

```
SkillRoute/
├── app.py                 # Flask application
├── requirements.txt       # Python dependencies
├── templates/
│   └── index.html        # Main landing page
├── static/
│   └── career-roadmap.pdf # Downloadable PDF (placeholder)
└── README.md             # This file
```

## Features

- Hero Section with CTA button
- Skill Assessment Form (Name, Email, Current Role)
- Career Insights Section with detailed content
- Embedded YouTube Video
- PDF Download Section
- External Resources Links (LinkedIn, Coursera, Job Portals)
- Footer with Social Links

## Next Steps

After the landing page is working, we'll implement:
- Google Analytics 4 (GA4) tracking
- Google Tag Manager (GTM) setup
- Custom dimensions and metrics
- Event tracking for buttons, forms, downloads, and scroll depth


