# ShopEase

ShopEase is a modern e-commerce website built with **Next.js**, **TypeScript**, and **Tailwind CSS**.

The application provides a basic online shopping experience, allowing users to explore products, search and filter the catalog, manage a shopping cart, and complete a simple checkout process.

## AI Workflow

This project demonstrates a **Multi-Stage AI Workflow Across UX Types**.

The workflow uses:

* **ChatGPT** — Chat-based AI
* **GitHub Copilot** — IDE-based AI

### Workflow Diagram

```text
┌──────────────┐
│   ChatGPT    │
│  Chat-Based  │
│      AI      │
└──────┬───────┘
       │
       │ Technical Specification
       ▼
┌──────────────┐
│   GitHub     │
│   Copilot    │
│  IDE-Based   │
│      AI      │
└──────┬───────┘
       │
       │ Generated Code
       ▼
┌──────────────┐
│   ShopEase   │
│   Next.js    │
│ Application  │
└──────────────┘
```

## Workflow

1. **ChatGPT** was used to analyze the e-commerce problem and generate a technical specification.
2. The specification was transferred to **GitHub Copilot** in VS Code.
3. **GitHub Copilot** used the specification to implement the ShopEase application.
4. The completed application was tested and pushed to a remote repository.

**ChatGPT → Technical Specification → GitHub Copilot → Working Application**

## Technologies

* Next.js
* TypeScript
* Tailwind CSS
* React
* Git and GitHub

## Getting Started

```bash
git clone <repository-url>
cd shopease
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

## Lab Objective

The objective of this project is to demonstrate how outputs from one AI UX type can be used as inputs for another AI UX type to solve a problem and reduce manual development effort.

This workflow is adaptable and can also be implemented using other chat-based and IDE-based AI tools.

