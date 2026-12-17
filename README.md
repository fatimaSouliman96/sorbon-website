# [sorbonne academy] — Website Redesign

A modern, responsive web application developed for **[Academy Name]** to modernize their digital presence, showcase training courses and announcements, and streamline visitor inquiries via an integrated email system.

**Live Preview:** [https://sorbon-website.vercel.app/]

## ✨ Key Features
* **Multi-Page Navigation:** Well-structured pages showcasing the academy's profile, available courses, programs, and announcements.
* **Interactive Forms:** Two dedicated forms (e.g., Contact & Course Registration) with input validation and automated email delivery via **Resend**.
* **Interactive Carousels:** Smooth image and news sliders powered by **Swiper.js**.
* **Responsive Design:** Fully adaptable layout across mobile, tablet, and desktop screens using **Bootstrap 5**.

## 👨‍💻 Project Context & My Role
This platform was developed as the final capstone project for a Front-End Web Development training program at **[Academy Name]**, under my technical supervision and mentorship.

* **Architecture & Integration:** Designed the overall project architecture using **Next.js** and integrated individual UI components built by the trainees in **React** into a unified, production-ready application.
* **Mentorship & Code Review:** Guided trainees through component structure, clean code practices, and responsive design using Bootstrap.
* **Core Systems:** Implemented routing, email service integration (**Resend**), and final performance optimizations.

## 🛠️ Tech Stack
* **Framework:** Next.js 14 (React 18)
* **Language:** TypeScript
* **Styling:** Bootstrap 5
* **UI Components:** Swiper.js
* **Email Service:** Resend

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env.local` file in the root directory and add your Resend API key:
   ```env
   RESEND_API_KEY=your_resend_api_key_here
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.
