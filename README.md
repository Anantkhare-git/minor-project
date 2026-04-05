# minor-project
An AI-powered job matching platform that extracts skills from student resumes and secures their credentials on the blockchain. Built as a 3rd-year minor project to make hiring transparent and tamper-proof. 🚀
<br># 🚀 VeriSkill: Decentralized Skill Verification & Job Matching platform

Hi there! 👋 Welcome to our 3rd-year minor project. 

Let’s be honest, the traditional hiring process has a trust issue. Students sometimes embellish resumes, and recruiters spend countless hours manually verifying claims. We wanted to build a project that tackles this real-world problem using a mix of modern tech: **AI + Web3**.

### 🤔 What does it actually do?
We built a dual-dashboard platform for Students and Recruiters:
1. **The AI Matchmaker:** When a student uploads their resume (PDF), our Python backend steps in. It reads the document, extracts their core skills, and calculates a percentage-based "Compatibility Score" against a target job role.
2. **The Blockchain Vault:** To prove the resume hasn't been faked or altered after the fact, our frontend generates a unique digital fingerprint (SHA-256 hash) of the file and locks it onto a public blockchain via MetaMask. 
3. **The Recruiter Portal:** Recruiters can view top-matching candidates and, with one click, verify the blockchain hash to ensure the credentials are 100% authentic.

### 🛠️ The Tech Stack (Our 1-Month Sprint)
We built this from scratch in 30 days, focusing on a lightweight, serverless-style architecture to keep things moving fast:

* **Frontend:** HTML5, CSS3 (Tailwind CSS via CDN), Vanilla JavaScript.
* **Backend / AI Logic:** Python (Flask), `PyPDF2` (for NLP text extraction).
* **Blockchain:** Solidity (Smart Contracts), `ethers.js`, MetaMask Wallet integration.

### 💡 Why we built this
As engineering students, we realize how hard it is to stand out. We wanted to build a system where **skills are verified by AI, and trust is enforced by code.** No fake credentials, no biased screening—just a transparent bridge between talent and opportunity.

---
*Created with ❤️ by [Anantkhare,Kunalrajak,Harshrajak,Ishantnamden,Atharvmangal]*
