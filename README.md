# -ai-phishing-url-detector
Machine Learning &amp; Streamlit web app to detect phishing URLs using Python.
#🛡️ AI Phishing URL Detector

A Machine Learning and Streamlit web application built with Python that analyzes website URLs for common security anomalies and predicts phishing risks in real time.

🚀 Features

• Automated URL Feature Extraction: Checks URL length, raw IP addresses, @ symbols, hyphen/dot counts, HTTPS encryption, and sensitive phishing keywords (login, verify, bank, update, secure).
• Random Forest Classifier: Trained using scikit-learn to classify URLs with a confidence score.
• Interactive Web Dashboard: Clean browser UI built with Streamlit for instant URL scanning and signal breakdown.

🛠️ Tech Stack

• Language: Python
• Machine Learning: Scikit-Learn, Pandas, Joblib
• Web Interface: Streamlit

💻 How to Run Locally

1. Clone or download this repository:bash
git clone https://github.com
cd -ai-phishing-url-detector
Use code with caution.
2. Install dependencies:bash
pip install -r requirements.txt
Use code with caution.
3. Train the model:bash
python train.py
Use code with caution.
4. Launch the web app:bash
streamlit run app.py
Use code with caution.
