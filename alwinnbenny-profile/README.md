<!-- Profile notes
GITHUB_USERNAME=alwinnbenny

GitHub renders literal image URLs. The visible markup below is already expanded.
After a handle change, edit GITHUB_USERNAME above and run these lines in PowerShell
from the repo root to refresh the typing header, account widgets and repo URLs.
Shields badges identify technologies and have no account parameter.

$path = (Resolve-Path README.md).Path
$source = [IO.File]::ReadAllText($path)
$handle = [regex]::Match($source, '(?m)^GITHUB_USERNAME=([A-Za-z0-9-]+)').Groups[1].Value
$split = $source.IndexOf([char]62) + 1
$body = $source.Substring($split) -replace '((?:username=|[?]user=|lines=%40|github[.]com/))[A-Za-z0-9-]+', ('${1}' + $handle)
[IO.File]::WriteAllText($path, $source.Substring(0, $split) + $body, [Text.UTF8Encoding]::new($false))
-->

<div align="center">
  <img src="assets/coding-room.svg" width="100%" alt="Alwin coding by a moonlit coastal window, with a steaming mug and a sleeping cat" />
</div>

<h1 align="center">Alwin Benny</h1>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;size=18&amp;pause=1500&amp;duration=2700&amp;color=8AD9C3&amp;background=0D1117&amp;center=true&amp;vCenter=true&amp;width=470&amp;height=42&amp;lines=%40alwinnbenny+builds+for+the+web%3BAnimating+interfaces+with+GSAP%3BExploring+machine+learning+in+Python" width="470" alt="Full-stack development, interface animation, and machine learning" />
</div>

<p align="center">
  I'm a full-stack developer in Kerala, India. I build web apps with React, TypeScript, and Node.js.<br>
  Right now I'm building scroll-driven interfaces and learning how to train image classifiers in Python.
</p>

## Tech stack

| | Core stack |
| --- | --- |
| Languages | ![TypeScript](https://img.shields.io/badge/TypeScript-18282D?style=flat&logo=typescript&logoColor=8AD9C3) ![JavaScript](https://img.shields.io/badge/JavaScript-18282D?style=flat&logo=javascript&logoColor=8AD9C3) ![Python](https://img.shields.io/badge/Python-18282D?style=flat&logo=python&logoColor=8AD9C3) |
| Frameworks &amp; libraries | ![React](https://img.shields.io/badge/React-18282D?style=flat&logo=react&logoColor=8AD9C3) ![Next.js](https://img.shields.io/badge/Next.js-18282D?style=flat&logo=nextdotjs&logoColor=8AD9C3) ![Three.js](https://img.shields.io/badge/Three.js-18282D?style=flat&logo=threedotjs&logoColor=8AD9C3) ![GSAP](https://img.shields.io/badge/GSAP-18282D?style=flat&logo=gsap&logoColor=8AD9C3) ![Lenis](https://img.shields.io/badge/Lenis-18282D?style=flat) |
| Tools &amp; runtimes | ![Node.js](https://img.shields.io/badge/Node.js-18282D?style=flat&logo=nodedotjs&logoColor=8AD9C3) ![Git](https://img.shields.io/badge/Git-18282D?style=flat&logo=git&logoColor=8AD9C3) |

## Featured projects

| Project | What I built |
| --- | --- |
| [MyJob](https://github.com/alwinnbenny/MyJob) | A MERN job board where employers post openings and candidates filter, save, and apply for jobs. |
| [Interior Design](https://github.com/alwinnbenny/Interior-Design) | A React interiors site with GSAP image reveals and smooth scrolling powered by Lenis. |
| [Fruit Quality Detection](https://github.com/alwinnbenny/fruit-detection) | A Python and OpenCV project that uses YOLOv8 to distinguish fresh fruit from rotten fruit. |

## Activity

<div align="center">
  <img width="258" src="https://github-readme-stats-fast.vercel.app/api?username=alwinnbenny&amp;show_icons=true&amp;hide_rank=true&amp;custom_title=GitHub+activity&amp;bg_color=0D1117&amp;title_color=8AD9C3&amp;text_color=C4D5CE&amp;icon_color=8AD9C3&amp;border_color=314750&amp;border_radius=5" alt="Alwin's GitHub activity statistics" />
  <img width="225" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=alwinnbenny&amp;layout=compact&amp;langs_count=4&amp;bg_color=0D1117&amp;title_color=8AD9C3&amp;text_color=C4D5CE&amp;icon_color=8AD9C3&amp;border_color=314750&amp;border_radius=5" alt="Language usage across Alwin's public repositories" />
  <img width="282" src="https://github-readme-streak-stats.herokuapp.com/?user=alwinnbenny&amp;background=0D1117&amp;border=314750&amp;ring=8AD9C3&amp;fire=8AD9C3&amp;currStreakNum=DCE8E1&amp;sideNums=DCE8E1&amp;currStreakLabel=8AD9C3&amp;sideLabels=C4D5CE&amp;dates=9CAFA9&amp;stroke=314750" alt="Alwin's current and longest contribution streaks" />
</div>

---

<div align="center">
  <a href="https://www.linkedin.com/in/alwinnbenny/">LinkedIn</a> ·
  <a href="https://alwin-benny.vercel.app/">Portfolio</a> ·
  <a href="mailto:alwinbennyofficial@gmail.com">Email</a>
  <p>Thanks for stopping by my little corner of the coast.</p>
</div>
