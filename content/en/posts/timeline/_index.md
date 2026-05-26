---
title: "Timeline"
layout: "page"
searchHidden: true
---

<style>
/* 密码框样式 */
.lock-container {
  text-align: center;
  margin: 3rem auto;
  max-width: 400px;
}
.lock-container input {
  padding: 10px 16px;
  font-size: 1rem;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--entry);
  color: var(--primary);
  width: 100%;
  margin-bottom: 12px;
  outline: none;
}
.lock-container button {
  padding: 10px 24px;
  font-size: 1rem;
  border: none;
  border-radius: 8px;
  background: var(--primary);
  color: var(--background);
  cursor: pointer;
  transition: opacity 0.2s;
}
.lock-container button:hover {
  background: var(--primary);
  color: var(--background);
}
.lock-error {
  color: #d94535;
  font-size: 0.9rem;
  margin-top: 8px;
  display: none;
}

/* 时间线整体容器 */
.timeline {
  position: relative;
  padding: 20px 0;
  margin: 2rem 0;
}
/* 中间竖线 */
.timeline::before {
  content: '';
  position: absolute;
  left: 30px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: var(--border);
}
/* 每个事件 */
.timeline-item {
  position: relative;
  margin-bottom: 30px;
  padding-left: 70px;
}
/* 时间节点圆点 */
.timeline-item::before {
  content: '';
  position: absolute;
  left: 24px;
  top: 5px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--primary);
  border: 2px solid var(--background);
  z-index: 1;
}
/* 事件年份 */
.timeline-year {
  font-weight: 700;
  font-size: 1.1rem;
  margin-bottom: 4px;
  color: var(--primary);
}
/* 事件描述 */
.timeline-content {
  font-size: 0.95rem;
  color: var(--secondary);
}

/* 隐藏自动生成的标题和面包屑 */
.page-header {
  display: none !important;
}

/* 介绍文字样式 */
.timeline-intro {
  font-size: 1rem;
  color: #999 ;
  margin-bottom: 2rem;
  line-height: 1.7;
}

.timeline-note {
  font-size: 0.9rem;
  color: var(--secondary);
  margin-top: 4px;
  font-style: italic;
}
</style>

<a href="/en/" style="display:inline-block;margin-bottom:4px;color:var(--secondary);text-decoration:none;font-size:16px;">Home</a>
<a href="/en/blog/" style="display:inline-block;margin-bottom:4px;color:var(--secondary);text-decoration:none;font-size:16px;">>>🏠Blog</a>
<h1 style="margin-top:0;margin-bottom:20px;font-size:2rem;">Timeline</h1>

<p class="timeline-intro">
  "My life."
</p>

<!-- Password lock screen -->
<div id="lock-screen" class="lock-container">
  <p style="color: var(--secondary); margin-bottom: 12px;">🔒 Enter password to view this page</p>
  <input type="password" id="password-input" placeholder="Password" onkeydown="if(event.key==='Enter')checkPassword()">
  <button onclick="checkPassword()" style="padding:10px 24px; font-size:1rem; border:1px solid var(--primary); border-radius:8px; background: transparent; color: var(--primary); cursor: pointer; transition: all 0.2s;">Verify</button>
  <div class="lock-error" id="lock-error">Wrong</div>
   <p style="color: var(--secondary); font-size: 0.5rem; margin-top: 12px;">Hint: Password is hahaha</p>
</div>

<!-- Protected content (hidden by default) -->
<div id="protected-content" style="display: none;">

<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-year">2025.09.14</div>
    <div class="timeline-content">Adopted my first cat: Wu Mo</div>
    <div class="timeline-note">Nickname: Little Gloves, male, born 2026.07.15, cow cat with a white spot on nose, a black spot on belly, and white mitts</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2025.09</div>
    <div class="timeline-content">Quit job, returned to Kunming</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2024.04</div>
    <div class="timeline-content">Joined Shaanxi Toutiao, started working and began learning to code</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2023.07</div>
    <div class="timeline-content">Graduated from university</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2022</div>
    <div class="timeline-content">Grandmother passed away</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2021</div>
    <div class="timeline-content">Fell into depression after changing dormitories; began exploring philosophy and astronomy</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2020.12</div>
    <div class="timeline-content">Started trading stocks</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2019.09</div>
    <div class="timeline-content">Entered Kunming University of Science and Technology Jinqiao College, became a university student</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2018.04</div>
    <div class="timeline-content">Uploaded my first fan edit video on Bilibili</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2017.03</div>
    <div class="timeline-content">Started learning Chinese brush calligraphy through online classes</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2016.09</div>
    <div class="timeline-content">Entered Shifan Affiliated Middle School, became a high school student</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2014</div>
    <div class="timeline-content">Got my first iPhone; started exploring Chinese metaphysics and Western pop culture</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2013.09</div>
    <div class="timeline-content">Entered Kunming No.8 Foreign Language School, became a middle school student</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2011</div>
    <div class="timeline-content">Became interested in astrology and began studying Western metaphysics</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2009</div>
    <div class="timeline-content">Grandfather passed away from heart attack, and younger uncle passed away from cerebral hemorrhage in the same year</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2008</div>
    <div class="timeline-content">Got the first computer at home; started watching TVB dramas and Korean pop culture</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2007.09</div>
    <div class="timeline-content">Entered Chuncheng Primary School, became a primary school student</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2003.09</div>
    <div class="timeline-content">Because my parents were busy making a living, I entered kindergarten early</div>
  </div>
  <div class="timeline-item">
    <div class="timeline-year">2001.01.18</div>
    <div class="timeline-content">One more of me appeared in the world</div>
  </div>
</div>

</div>

<script>
function checkPassword() {
  const input = document.getElementById('password-input').value;
  if (input === '2333') {
    document.getElementById('lock-screen').style.display = 'none';
    document.getElementById('protected-content').style.display = 'block';
  } else {
    document.getElementById('lock-error').style.display = 'block';
  }
}
</script>