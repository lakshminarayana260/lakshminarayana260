<div align="center">

<!-- HEADER BANNER -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20My%20Profile&fontSize=38&fontColor=ffffff&animation=fadeIn"/>
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20My%20Profile&fontSize=38&fontColor=ffffff&animation=fadeIn" alt="Banner"/>
</picture>

<br/>

# Hey there, I'm Lakshmi Narayana 👋

<img src="https://github.com/lakshminarayana260font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=EF93C4&center=true&vCenter=true&width=650&lines=Python+Developer;Django+Developer;SQL+Enthusiast;Aspiring+Software+Engineer;Always+Learning+New+Things!" alt="Typing SVG"/>

<br/>

<a href="https://github.com/lakshminarayana260">
<img src="https://img.shields.io/github/followers/lakshminarayana260?label=Followers&style=for-the-badge&color=EF93C4&labelColor=161B22" alt="Followers"/>
</a>

<a href="https://github.com/lakshminaryana260?tab=repositories">
<img src="https://img.shields.io/github/stars/lakshminaryana260?label=Stars&style=for-the-badge&color=F8BBD0&labelColor=161B22" alt="Stars"/>
</a>

<img src="https://komarev.com/ghpvc/?username=lakshminaryana260&label=Profile+Views&color=FF69B4&style=for-the-badge" alt="Profile Views"/>

<br/><br/>

<img src="https://img.shields.io/badge/Python-Developer-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Django-Developer-092E20?style=flat-square&logo=django&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Open_to-Learning-FF69B4?style=flat-square"/>

</div>

---

<h2 align="center">🌸 About Me</h2>

<table align="center" width="100%">
<tr>
<td width="65%" valign="middle">

### Hello! I'm Lakshmi Narayana 💗

- 🎓 B.Com Computers Graduate.
- 💻 Aspiring Software Developer.
- 🐍 Python Developer.
- 🌐 Django Web Developer.
- 🗄️ SQL and Database Enthusiast.
- 🚀 Interested in building web applications.
- 🌱 Always learning new technologies.
- 🎯 Goal: Become a Professional Software Engineer.
- 📍 Bengaluru, India.

**My Motto:**

Learn every day, build something useful, and never stop growing!

</td>

<td width="35%" align="center" valign="middle">

<img src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png" width="200" alt="Developer Avatar"/>

</td>
</tr>
</table>

---

<h2 align="center">🛠️ My Tech Stack</h2>

<div align="center">

### Programming Languages

<img src="https://skillicons.dev/icons?i=python,html,css,js" alt="Programming Languages"/>

### Frameworks

<img src="https://skillicons.dev/icons?i=django,bootstrap" alt="Frameworks"/>

### Databases

<img src="https://skillicons.dev/icons?i=mysql,sqlite" alt="Databases"/>

### Development Tools

<img src="https://skillicons.dev/icons?i=git,github,vscode" alt="Development Tools"/>

</div>

---

<h2 align="center">📊 GitHub Statistics</h2>

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=lakshminarayana260&show_icons=true&theme=radical&bg_color=0D1117&title_color=EF93C4&icon_color=FF69B4&text_color=F8BBD0&hide_border=true" alt="GitHub Stats"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lakshminarayana260&layout=compact&theme=radical&bg_color=0D1117&title_color=EF93C4&text_color=F8BBD0&hide_border=true" alt="Top Languages"/>

<br/><br/>

<img width="70%" src="https://streak-stats.demolab.com?user=lakshminarayana260&theme=radical&hide_border=true&background=0D1117&ring=EF93C4&fire=FF69B4&currStreakLabel=F8BBD0&sideLabels=EF93C4&dates=F8BBD0" alt="GitHub Streak"/>

</div>

---

<h2 align="center">📈 Contribution Activity</h2>

<div align="center">

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=lakshminarayana260&bg_color=0D1117&color=F8BBD0&line=FF69B4&point=EF93C4&area=true&hide_border=true&custom_title=My%20GitHub%20Activity" alt="Contribution Activity"/>

</div>

---

<h2 align="center">🐍 Contribution Snake</h2>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lakshminarayana260/lakshminarayana260/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lakshminarayana260/lakshminarayana260/output/github-contribution-grid-snake.svg"/>
  <img alt="Contribution Snake" src="https://raw.githubusercontent.com/lakshminarayana260/lakshminarayana260/output/github-contribution-grid-snake.svg"/>
</picture>

</div>

<!--
================================================
GITHUB ACTION SETUP
================================================

Create this file in your profile repository:

.github/workflows/snake.yml

Paste the following code into that file.
-->

    name: Generate Contribution Snake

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
              github_user_name: lakshminaryana260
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

---

<h2 align="center">🚀 Featured Projects</h2>

<div align="center">

<a href="https://github.com/lakshminarayana260">
<img src="https://github-readme-stats.vercel.app/api/pin/?username=lakshminarayana260&repo=YOUR_PROJECT_1&theme=radical&bg_color=0D1117&title_color=EF93C4&hide_border=true" alt="Project 1"/>
</a>

<a href="https://github.com/lakshminarayana260">
<img src="https://github-readme-stats.vercel.app/api/pin/?username=lakshminarayana260&repo=YOUR_PROJECT_2&theme=radical&bg_color=0D1117&title_color=EF93C4&hide_border=true" alt="Project 2"/>
</a>

</div>

---

<h2 align="center">💌 Connect With Me</h2>

<p align="center">
Let's connect, collaborate, and create something amazing together!
</p>

<div align="center">

<a href="https://github.com/lakshminaryana260">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

<a href="www.linkedin.com/in/eragam-lakshminarayana-29b867459>
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>

<a href="https://x.com/YOUR_X_USERNAME">
<img src="https://img.shields.io/badge/X-Follow-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/>
</a>

<a href="https://www.instagram.com/YOUR_INSTAGRAM_USERNAME/">
<img src="https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
</a>

<a href="https://www.tiktok.com/@YOUR_TIKTOK_USERNAME">
<img src="https://img.shields.io/badge/TikTok-Follow-000000?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok"/>
</a>

<a href="https://www.youtube.com/@YOUR_YOUTUBE_USERNAME">
<img src="https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"/>
</a>

<a href="mailto:lakshminarayanaeragam1@gmail.com">
<img src="https://img.shields.io/badge/Email-Contact-EF93C4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>

</div>

---

<!-- FOOTER -->

<div align="center">

<h3>💗 Thank You for Visiting My GitHub Profile!</h3>

⭐ Feel free to explore my repositories and follow my coding journey.

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=130&section=footer&animation=twinkling" alt="Pink Waving Footer"/>

### ✨ Keep Learning • Keep Building • Keep Growing ✨

<sub>Made with 💗 by Lakshmi Narayana</sub>

</div>
