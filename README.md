# Phishing URL Detector for Credit-Card Scams

> This project is **Episode 1: The link that wanted your card** of [Alpha Analyst](https://alpha-analyst.github.io/#ep-phishing-detector), my portfolio told as a manga.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-web%20app-F97316)

**▶ Try it now, no install:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Alpha-analyst/Detecting-and-Preventing-Phishing-Attacks-Targeting-Credit-Card-Information/blob/main/finalML.ipynb)

Paste a link and this app tells you whether it looks like a **phishing page built to steal card details**. It shows the prediction probabilities and keeps a running dashboard of everything checked in the session.

## Features used by the model

The model reads only the URL. It never opens the page.

| Feature | Why it matters |
|---|---|
| URL length | Phishing links are often long and padded |
| HTTPS | Missing TLS is a warning sign |
| Number of dots in the domain | Deep subdomains imitate real brands (`secure.bank.com.evil.io`) |
| Suspicious keywords | `credit`, `card`, `secure`, `login`, `verify`, `account` |
| Shannon entropy | Random-looking strings point to generated domains |
| IP address as host | Real banks don't host on raw IPs |
| Special characters | Encoded and obfuscated paths |

A **Random Forest** classifier (100 trees) scores these features, and a **Gradio** interface shows a probability pie chart and a prediction-count dashboard.

## Run it

```bash
git clone https://github.com/Alpha-analyst/Detecting-and-Preventing-Phishing-Attacks-Targeting-Credit-Card-Information.git
cd Detecting-and-Preventing-Phishing-Attacks-Targeting-Credit-Card-Information
pip install -r requirements.txt
python app.py
```

The notebook version (`finalML.ipynb`) runs in Google Colab with the button above. Its last cell prints a public link to the live app.

## Limitations and roadmap

This is a **prototype**. Out of the box the model trains on a small seed set of example URLs, so its predictions show how the method works but are not production-grade.

- [ ] Train on a labelled public dataset (PhishTank or the UCI Phishing Websites dataset)
- [ ] Report precision, recall and ROC-AUC
- [ ] Add domain-age and WHOIS features
- [ ] Deploy on Hugging Face Spaces

## Author

<a href="https://github.com/Alpha-analyst"><img src="https://raw.githubusercontent.com/Alpha-analyst/Alpha-analyst/main/assets/avatar.png" width="60" align="left" style="margin-right:12px;border-radius:50%" alt="Subhadip Pal"></a>

**Subhadip Pal**, MBA (Business Analytics & Finance) · [GitHub](https://github.com/Alpha-analyst)
