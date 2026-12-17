# AI-Based Emotion Detection

A Python-based Natural Language Processing (NLP) application that analyses text and identifies the emotions expressed in it using IBM Watson NLP emotion detection capabilities.

The application integrates emotion analysis into a Flask-based web application, allowing users to submit text and view the detected emotions along with the dominant emotion.

## Project Overview

Emotion detection is an NLP task that identifies emotional signals in written text. This project uses IBM Watson's emotion detection service to analyse text across five emotion categories:

- Joy
- Anger
- Disgust
- Fear
- Sadness

The application processes the analysis results and identifies the dominant emotion based on the detected emotion scores.

## Key Features

- **Emotion Detection:** Analyses text to identify five major emotions.
- **Dominant Emotion Identification:** Determines the strongest emotion in the input.
- **IBM Watson NLP Integration:** Connects an external NLP service with a Python application.
- **Flask Web Application:** Provides a web-based interface for submitting text.
- **Input Validation:** Handles invalid or incomplete user input.
- **Unit Testing:** Includes tests to validate emotion detection functionality.
- **Code Quality:** Includes static code analysis using PyLint.

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| NLP Service | IBM Watson NLP |
| Web Framework | Flask |
| API Integration | REST API |
| Frontend | HTML, JavaScript |
| Testing | Python Unit Testing |
| Code Quality | PyLint |

## Application Workflow

1. The user enters a text statement through the web interface.
2. The Flask application receives the input.
3. The emotion detection module processes the text using IBM Watson NLP.
4. The application retrieves the emotion scores.
5. The dominant emotion is identified.
6. The results are returned and displayed to the user.

## Project Structure

```text
oaqjp-final-project-emb-ai/
│
├── EmotionDetection/
│   └── emotion_detector.py
│
├── static/
│   └── mywebscript.js
│
├── templates/
│   └── index.html
│
├── emotion_detection.py
├── server.py
├── test_emotion_detection.py
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.x
- pip
- Internet connectivity for accessing the NLP service

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/ishikach21/oaqjp-final-project-emb-ai.git
```

**2. Navigate to the project directory**

```bash
cd oaqjp-final-project-emb-ai
```

**3. Install the required Python dependencies**

Install the packages required by the application, including Flask and the HTTP client used for the NLP service.

### Run the Application

Start the Flask server:

```bash
python server.py
```

Open the local application in your browser using the address and port configured in `server.py`.

## Example

**Input:**

```text
I am extremely happy and excited about this achievement!
```

**Expected Result:**

The application analyses the input and returns emotion scores. Joy is expected to be the dominant emotion for this example.

Actual scores depend on the NLP service's analysis.

## Testing

The project includes a unit test module:

```text
test_emotion_detection.py
```

Run the tests using:

```bash
python -m unittest test_emotion_detection.py
```

## Code Quality

PyLint was used for static code analysis to review code quality and improve compliance with Python coding conventions.

## Learning Outcomes

Through this project, I gained practical experience in:

- Integrating an external NLP service into a Python application.
- Working with REST-based API communication.
- Developing a Flask-based application.
- Processing and interpreting emotion detection results.
- Implementing input validation and error handling.
- Writing unit tests.
- Applying static code analysis using PyLint.

## Future Improvements

- Add visualisations for emotion scores.
- Support batch processing of text inputs.
- Extend the application for customer feedback analysis.
- Improve automated test coverage.
- Explore cloud deployment and application monitoring.

## Author

**Ishika Chaudhary**

- GitHub: https://github.com/ishikach21
- LinkedIn: (https://www.linkedin.com/in/chaudhary-ishika/)

---

Developed as part of the IBM Applied AI / Emotion Detection project coursework.
