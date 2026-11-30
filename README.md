# Azure-based Portfolio Website

![Azure](https://img.shields.io/badge/Microsoft_Azure-Serverless-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Python](https://img.shields.io/badge/Python-Azure_Functions-3776AB?style=flat&logo=python&logoColor=white)
![Cosmos DB](https://img.shields.io/badge/Azure-Cosmos_DB-0089D6?style=flat)
![JavaScript](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JS-F7DF1E?style=flat&logo=javascript&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat)

---

## Table of Contents

- [Key Features & Tech Stack](#key-features--tech-stack)
- [Overview](#overview)
- [Demo Screenshot](#demo-screenshot)
- [Installation & Usage](#installation--usage)
- [Outcome](#outcome)
- [Reflections: Tradeoffs & Challenges](#reflections-tradeoffs--challenges)
- [Next Steps & Call to Action](#next-steps--call-to-action)
- [Conclusion](#conclusion)
- [License](#license)
- [Citations & Acknowledgments](#citations--acknowledgments)

---

## Key Features & Tech Stack

- **Frontend:** Plain HTML, CSS, and vanilla JavaScript hosted as a static site on **Azure Static Web Apps / Blob Storage**.
- **Serverless Backend API:** **Python** running on **Azure Functions** to handle incoming requests, update counts, and return JSON responses without managing a dedicated server.
- **Cloud Database:** **Azure Cosmos DB (Table API)** for persistent, low-latency NoSQL storage of the live visitor count.
- **Automated CI/CD:** **GitHub Actions** workflows that run automated tests (`pytest`) and deploy both frontend and backend updates automatically on every push to `main`.
- **Credential Security:** Database endpoint URIs and access keys are isolated in **Azure Environment Variables** rather than hardcoded in source control.

---

## Overview

A standard portfolio website is just a collection of static files sitting on a host. This project turns a personal portfolio into a full-stack, serverless cloud application on **Microsoft Azure**—complete with a live backend API, a cloud database, and an automated deployment pipeline.

Instead of paying for an always-on virtual machine to serve a lightweight site, every component runs on demand. When someone opens the page, the site automatically fetches and updates a real-time visitor counter stored in the cloud, demonstrating end-to-end cloud architecture, API integration, and modern DevOps practices.

### How It Works Step by Step

1. **Page Load:** A visitor opens the website, and Azure serves the static HTML, CSS, and JavaScript files directly to their browser.
2. **API Request:** Client-side JavaScript sends a request to the serverless Python endpoint hosted on **Azure Functions**.
3. **Database Update:** The Python function connects to **Azure Cosmos DB**, increments the stored visitor counter by 1, and returns the updated total.
4. **Live Display & Automated Updates:** The browser displays the new visitor count in real time, while **GitHub Actions** automatically tests and deploys any code changes pushed to `main`.

---

## Demo Screenshot
<img width="829" height="603" alt="image" src="https://github.com/user-attachments/assets/1655e327-e9cb-4e0d-a0ac-a9fbe8db9894" />

---

## Installation & Usage

### Prerequisites
* An Azure account.
* Azure CLI installed locally.
* Python 3.x installed.

### Local Development
1. Clone the repository: `git clone https://github.com/DanielKaeseberg/CloudResume.git`
2. Navigate to the backend directory and install dependencies: `pip install -r requirements.txt`
3. Run the Azure Function locally using Azure Functions Core Tools.
4. Open the `index.html` file in your browser to test the frontend connection to the local API.

### Deployment
This project uses GitHub Actions for CI/CD. Pushing to the `main` branch automatically triggers the deployment of the frontend to Azure Static Web Apps and the Python backend to Azure Functions.

---

## Next Steps & Call to Action

Planned improvements for this project include:

- **Infrastructure as Code (IaC):** Migrate the Azure resource setup (Static Web Apps, Functions, and Cosmos DB) into **Terraform** or **Azure Bicep** templates for one-command reproducible deployments.
- **Observability & Security Hardening:** Add **Azure Application Insights** telemetry dashboards and basic rate limiting on the visitor-counter endpoint to prevent automated refresh spam.
- **Custom Domain & Analytics:** Expand API metrics to track unique daily visits alongside total page loads.

### Get Involved

Feedback and suggestions are always welcome:
- **Issues & PRs:** Feel free to open a GitHub Issue or submit a Pull Request if you spot a bug or have an architecture improvement. Please follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/).
- **Connect:** [GitHub](https://github.com/DanielKaeseberg) · [LinkedIn](https://www.linkedin.com/in/daniel-kaeseberg) · [Email](mailto:daniel.kaeseberg@gmail.com)

---

## Conclusion

Thank you for checking out this project! Building this site was a hands-on way to move beyond static web pages and wire together a real serverless backend, NoSQL database, and CI/CD workflow on Microsoft Azure. Feel free to explore the repository, test the local setup, or reach out if you'd like to talk cloud engineering.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
