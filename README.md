# Student Speaking Assessment Report Page

This is a functional prototype of a Student Speaking Assessment Report Page built with **React**, **Vite**, and **Tailwind CSS**. It displays a student's speaking test results, including an overall score, a radar chart visualization of skills, and dynamic descriptive feedback.

## 🚀 How to Run

1.  **Install Dependencies**:
    ```bash
    npm install
    ```

2.  **Start Development Server**:
    ```bash
    npm run dev
    ```
    Open [http://localhost:5173](http://localhost:5173) in your browser.

## 📂 Project Structure

-   `src/components/ReportPage.jsx`: The main component rendering the report.
-   `src/data/mockData.json`: Contains the mock student data (scores 0-9).
-   `src/utils/feedback.js`: Logic for generating feedback text based on scores.
-   `tailwind.config.js`: Tailwind CSS configuration.

## 🧠 Feedback Logic

The feedback text is dynamically generated based on the `overallScore` using the function in `src/utils/feedback.js`:

-   **Score ≥ 8**: "Excellent performance with strong control."
-   **Score 6 - 7.9**: "Good performance with minor inaccuracies."
-   **Score < 6**: "Needs improvement."

## 📊 Data Source

The data is stored in `src/data/mockData.json`. You can modify this file to test different scores and see the UI update automatically.

```json
{
  "student": {
    "name": "Jeevan Chopra",
    "overallScore": 7,
    "skills": {
      "pronunciation": 8.3,
      "fluency": 9,
      "vocabulary": 6.2,
      "grammar": 6.2
    }
    ...
  }
}
```
