<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20My%20Profile&fontSize=40&fontColor=ffffff&animation=fadeIn"/>
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20My%20Profile&fontSize=40&fontColor=ffffff&animation=fadeIn" alt="Banner"/>
</picture>

# Hey there, I'm lakshminarayana 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=EF93C4&center=true&vCenter=true&width=650&lines=Python+Developer;Django+Developer;SQL+Enthusiast;Future+Software+Engineer;Always+Learning+New+Things!" alt="Typing SVG"/>

<br/>

<img src="https://img.shields.io/github/followers/[YOUR_USERNAME]?label=Followers&style=for-the-badge&color=EF93C4&labelColor=161B22"/>
<img src="https://img.shields.io/github/stars/[YOUR_USERNAME]?label=Stars&style=for-the-badge&color=F8BBD0&labelColor=161B22"/>
<img src="https://komarev.com/ghpvc/?username=[YOUR_USERNAME]&label=Profile+Views&color=FF69B4&style=for-the-badge"/>

<br/><br/>

<img src="https://img.shields.io/badge/Python-Developer-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Django-Developer-092E20?style=flat-square&logo=django&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Open%20to-Learning-FF69B4?style=flat-square"/>

</div>

---

<h2 align="center">🌸 About Me</h2>

<table align="center" width="100%">
<tr>
<td width="65%" valign="middle">

### Hello! I'm Balu 💗

- 🎓 B.Com Computers Graduate.
- 💻 Aspiring Software Developer.
- 🐍 Python Developer.
- 🌐 Django Web Developer.
- 🗄️ Interested in SQL and databases.
- 🚀 Building projects and improving my coding skills.
- 🌱 Always learning new technologies.
- 🎯 Goal: Become a professional Software Engineer.
- 📍 Bengaluru, India.

**My Motto:** Learn every day, build something useful, and never stop growing!

</td>
<td width="35%" align="center">

<img src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png" width="200" alt="Developer Avatar"/>

</td>
</tr>
</table>

---

<h2 align="center">🛠️ My Tech Stack</h2>

<div align="center">

### Programming Languages
<img src="https://skillicons.dev/icons?i=python,html,css,js"/>

### Frameworks
<img src="https://skillicons.dev/icons?i=django,bootstrap"/>

### Databases
<img src="https://skillicons.dev/icons?i=mysql,sqlite"/>

### Tools
<img src="https://skillicons.dev/icons?i=git,github,vscode"/>

</div>

---

<h2 align="center">📊 GitHub Statistics</h2>

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=[YOUR_USERNAME]&show_icons=true&theme=radical&bg_color=0D1117&title_color=EF93C4&icon_color=FF69B4&text_color=F8BBD0&hide_border=true"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=[YOUR_USERNAME]&layout=compact&theme=radical&bg_color=0D1117&title_color=EF93C4&text_color=F8BBD0&hide_border=true"/>

<br/><br/>

<img width="70%" src="https://streak-stats.demolab.com?user=[YOUR_USERNAME]&theme=radical&hide_border=true&background=0D1117&ring=EF93C4&fire=FF69B4&currStreakLabel=F8BBD0&sideLabels=EF93C4&dates=F8BBD0"/>

</div>

---

<h2 align="center">📈 Contribution Activity</h2>

<div align="center">

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=[YOUR_USERNAME]&bg_color=0D1117&color=F8BBD0&line=FF69B4&point=EF93C4&area=true&hide_border=true"/>

</div>

---

<h2 align="center">🐍 Contribution Snake</h2>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-contribution-grid-snake.svg"/>
  <img alt="Contribution Snake" src="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-contribution-grid-snake.svg"/>
</picture>

</div>

<!--
Create this file:
.github/workflows/snake.yml

Paste the following GitHub Action:
-->

```yaml
name: Generate Snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Snake
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Publish Snake
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
