
<!-- ========================================== -->
<!--          JANA - GITHUB PROFILE             -->
<!-- ========================================== -->

<div align="center">

# 👋 Hi, I'm Jana!

### 💻 Aspiring Software Developer | Java Developer | ServiceNow Certified Professional

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=7AA2F7&center=true&vCenter=true&width=650&lines=Computer+Science+Engineering+Student;Java+%7C+ServiceNow+%7C+Python;Building+Practical+Software+Solutions;Exploring+AI+and+Modern+Technologies" alt="Typing SVG" />

<p>
  <a href="https://github.com/Jana1721">
    <img src="https://img.shields.io/github/followers/Jana1721?label=Followers&style=for-the-badge&color=blue" />
  </a>
  <a href="https://github.com/Jana1721?tab=repositories">
    <img src="https://img.shields.io/badge/Public%20Repositories-Explore-blue?style=for-the-badge&logo=github" />
  </a>
</p>

</div>

---

## 🚀 About Me

- 🎓 Computer Science Engineering student at Karpagam College of Engineering.
- 💻 Interested in Software Development and Enterprise Technologies.
- ☕ Currently strengthening my Java programming and DSA skills.
- ☁️ ServiceNow Certified System Administrator (CSA).
- 🛠️ ServiceNow Certified Application Developer (CAD).
- 🤖 Interested in Artificial Intelligence and practical application development.
- 🌱 Always learning, building, and improving my technical skills.

---

## 🧰 Technical Skills

### Programming Languages
<p>
  <img src="https://skillicons.dev/icons?i=java,python,html,css" />
</p>

### Platforms & Tools
<p>
  <img src="https://skillicons.dev/icons?i=servicenow,git,github,vscode,eclipse" />
</p>

### Areas of Interest

- Java Programming
- Object-Oriented Programming
- Data Structures and Algorithms
- ServiceNow Application Development
- IT Service Management (ITSM)
- Artificial Intelligence Integration
- REST API Integration

---

## 🏆 Certifications

<p>
  <img src="https://img.shields.io/badge/ServiceNow-Certified%20System%20Administrator-00A5E5?style=for-the-badge&logo=servicenow&logoColor=white" />
</p>

<p>
  <img src="https://img.shields.io/badge/ServiceNow-Certified%20Application%20Developer-00A5E5?style=for-the-badge&logo=servicenow&logoColor=white" />
</p>

---

## 💡 Featured Projects

### 1. 🤖 Skillmatch AI

AI-powered career preparation and job-matching platform.

- Job description analysis through text input.
- AI-powered mock interview experience.
- Text-to-speech functionality.
- GitHub profile and link verification.
- Skill gap analysis and personalized insights.
- Dashboard for interview and skill tracking.

### 2. 🍽️ Campus Dining Management System

A ServiceNow-based campus food ordering and management solution.

- Online food ordering and pickup slot booking.
- Menu and order management.
- Real-time order status tracking.
- Role-based access control.
- Kitchen and manager dashboards.
- Automated notifications using ServiceNow.

### 3. 🎓 Student Issue Management System

A ServiceNow application for managing and tracking student issues.

- Student issue submission and tracking.
- Business Rules and Client Scripts.
- UI Policies for dynamic form behavior.
- Role-based access management.
- Automated issue management workflow.

### 4. 👁️ Gaze Tracking Attention System

A Python-based computer vision project.

- Eye and gaze tracking using OpenCV.
- Facial landmark detection.
- Attention monitoring.
- Real-time visual analysis.

---

## 📊 GitHub Statistics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Jana1721&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jana1721&layout=compact&theme=tokyonight&hide_border=true" />

<img width="90%" src="https://streak-stats.demolab.com?user=Jana1721&theme=tokyonight&hide_border=true" />

</div>

---

## 🐍 Contribution Activity

<div align="center">

<img src="https://raw.githubusercontent.com/Jana1721/Jana1721/output/github-contribution-grid-snake-dark.svg" alt="GitHub Contribution Snake" />

</div>

---

## 🎯 Current Goals

- 📚 Master Java and Object-Oriented Programming.
- 🧠 Improve problem-solving and DSA skills.
- 💻 Build real-world software applications.
- ☁️ Explore advanced ServiceNow development.
- 🤖 Develop AI-powered applications.
- 🚀 Grow as a professional software developer.

---

## 🤝 Connect With Me

<div align="center">

<a href="https://www.linkedin.com/in/jana1721">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" />
</a>

<a href="https://github.com/Jana1721">
  <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github" />
</a>

</div>

---

<div align="center">

### 💬 "Consistency is the key to turning learning into achievement."

⭐ Thanks for visiting my profile! Let's connect and grow together.

</div>

name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - name: Generate Snake
        uses: Platane/snk@v3
        with:
          github_user_name: Jana1721
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Deploy to Output Branch
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
          publish_branch: output
          force_orphan: true
