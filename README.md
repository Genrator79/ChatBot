# Coding Instructor AI

A clean, dark-mode web interface for a detailed Coding Instructor AI, powered by Google's Gemini API.

## 🚀 Features

*   **Focused Coding Assistance**: The AI is prompted to specifically act as a coding instructor, providing detailed answers to programming queries while dismissing non-coding questions.
*   **Clean UI**: a simplified, distraction-free dark mode interface.
*   **Real-time Interaction**: Direct integration with the Gemini API for fast responses.
*   **Syntax Highlighting**: Code snippets in responses are automatically formatted for readability.

## 🛠️ Setup & Usage

1.  **Clone or Download** the repository.
2.  **Open `index.html`** in your code editor.
3.  **Configure API Key**:
    *   Locate the line inside the `<script>` tag:
        ```javascript
        const GEMINI_API_KEY = "YOUR_API_KEY_HERE";
        ```
    *   Replace `"YOUR_API_KEY_HERE"` with your actual Google Gemini API key. You can get one from [Google AI Studio](https://aistudio.google.com/).
4.  **Run**: simply open `index.html` in your web browser.

## 🔧 Technologies

*   **HTML5 & CSS3** (Vanilla, embedded styles)
*   **JavaScript** (Vanilla, ES6+)
*   **API**: Google Gemini (via `gemini-1.5-flash` model)

## 📝 Notes

*   This project is a single-file application (`index.html`) containing all structure, styling, and logic for ease of use.
*   Ensure you have an active internet connection for the API to function.
