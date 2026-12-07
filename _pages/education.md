---
layout: archive
title: "Education"
permalink: /education/
author_profile: true
---
{% comment %}
CLASS REFERENCE (styles are in _sass/layout/_page.scss)
edu-t       wraps the whole page
edu-side    left column: years and logo
edu-years   years in italics
edu-logo    university logo
edu-main    details column
edu-degree  degree title (bold)
edu-meta    college and dates (muted)
edu-photo   campus photo
oxford/nust heading colour for each university
{% endcomment %}

<div class="edu-t">
  <h1>Education</h1>

  <article>
    <div class="edu-side">
      <img class="edu-logo" src="/images/oxford-logo.png" alt="Oxford logo">
      <div class="edu-years">2025 – 2026</div>
    </div>
    <div class="edu-main">
      <h2 class="oxford">University of Oxford</h2>
      <div class="edu-degree">Master of Science in Mathematical and Theoretical Physics</div>
      <div class="edu-meta">College: Lady Margaret Hall · Oct 2025 – June 2026</div>
      <h3>Scholarships:</h3>
      <ul>
        <li>Oxford Pakistan Programme Graduate Scholarship</li>
        <li>British Council’s GREAT Scholarship</li>
      </ul>
      <h3>Dissertation:</h3>
      <div class="edu-dissertation">
        <a href="/research/#dissertation">
        Warp Dynamics and Corrugation Waves in Self-Gravitating Razor-Thin Discs.
        </a>
        </div>
    </div>
    <figure class="edu-photo">
      <button type="button" onclick="this.nextElementSibling.showModal()">
        <img src="/images/oxford-campus.jpg" alt="View Radcliffe Camera full size">
      </button>
      <dialog onclick="this.close()">
        <img src="/images/oxford-campus.jpg" alt="Radcliffe Camera, Oxford">
      </dialog>
      <figcaption>Radcliffe Camera, Oxford</figcaption>
    </figure>
  </article>

  <article>
    <div class="edu-side">
      <img class="edu-logo" src="/images/nust-logo.png" alt="NUST logo">
      <div class="edu-years">2020 – 2024</div>
    </div>
    <div class="edu-main">
      <h2 class="nust">National University of Sciences and Technology</h2>
      <div class="edu-degree">Bachelor of Science in Physics</div>
      <div class="edu-meta">Theoretical and Mathematical Physics · Oct 2020 – Jun 2024</div>
      <h3>Honors:</h3>
      <ul>
        <li>President’s Gold Medal</li>
        <li>Rector’s Gold Medal</li>
        <li>Best Community Service Student Award</li>
        <li>Community Service Learning Merit Certificate</li>
        <li>Best Project at Open House</li>
      </ul>
      <h3>Scholarships:</h3>
      <ul>
        <li> Merit-based Financial Assistance</li>
        <li>Punjab Benevolent Fund Educational Scholarship</li>
      </ul>
      <h3>Final Year Project (FYP):</h3>
      <div class="edu-dissertation">
      <a href="/research/#fyp">
        Gravitomagnetic Contributions to the Flattening of Rotation Curves.
      </a>
      </div>
    </div>
    <figure class="edu-photo">
      <button type="button" onclick="this.nextElementSibling.showModal()">
        <img src="/images/nust-campus-v2.png" alt="View NUST Main Office full size" style="transform: scale(1.5); transform-origin: 50% 65%;">
      </button>
      <dialog onclick="this.close()">
        <img src="/images/nust-campus-v2.png" alt="Main Office, NUST, Islamabad">
      </dialog>
      <figcaption>
        Main Office, NUST, Islamabad<br>
        <small>Photo: Abdul Rehman, via Google Maps</small>
      </figcaption>
    </figure>
  </article>


  <article>
    <div class="edu-side">
      <img class="edu-logo" src="/images/gcl-logo.png" alt="GCL logo">
      <div class="edu-years">2018 – 2020</div>
    </div>
    <div class="edu-main">
      <h2 class="gcl">Government College Lahore</h2>
      <div class="edu-degree">Higher Secondary School Certificate</div>
      <div class="edu-meta">Pre-Engineering Group · Sept 2018 – Sept 2020</div>
      <h3>Honors:</h3>
      <ul>
        <li>1st Position Award</li>
      </ul>
      <h3>Scholarships:</h3>
      <ul>
        <li>Punjab Benevolent Fund Educational Scholarship</li>
        <li>Dr. Nisar Ahmad Rana Scholarship</li>
      </ul>
    </div>
    <figure class="edu-photo">
      <button type="button" onclick="this.nextElementSibling.showModal()">
        <img src="/images/gcl-campus-v1.png" alt="View Gothic Lady, GCL, full size" style="object-position: left top; transform: scale(1.3); transform-origin: 50% 20%;">
      </button>
      <dialog onclick="this.close()">
        <img src="/images/gcl-campus-v1.png" alt="Gothic Lady, GCL, Lahore">
      </dialog>
      <figcaption>
        "Gothic Lady", GCL, Lahore<br>
        <small>Photo Enhanced by GPT's ImageGen</small>
      </figcaption>
    </figure>
  </article>

  <article>
    <div class="edu-side">
      <img class="edu-logo" src="/images/cms-logo-v3.png" alt="CMS logo">
      <div class="edu-years">2016 – 2018</div>
    </div>
    <div class="edu-main">
      <h2 class="cms">Crescent Model Higher Secondary School</h2>
      <div class="edu-degree">Secondary School Certificate</div>
      <div class="edu-meta">Science Group · Mar 2016 – July 2018</div>
      <h3>Scholarships:</h3>
      <ul>
        <li>Merit Scholarship</li>
        <li>Punjab Benevolent Fund Educational Scholarship</li> 
        <li>National Intelligence Scholarship</li> 
        <li>Dr. Nisar Ahmad Rana Scholarship</li> 
        <li>Chairman Scholarship</li>
      </ul>
    </div>
    <figure class="edu-photo">
      <button type="button" onclick="this.nextElementSibling.showModal()">
        <img src="/images/cms-campus.png" alt="View Main Building, Crescent Model School" style="object-position: center top; transform: scale(1.2); transform-origin: 45% 30%;">
      </button>
      <dialog onclick="this.close()">
        <img src="/images/cms-campus.png" alt="Main Building, Crescent Model School, Lahore">
      </dialog>
      <figcaption>
        Main Building, CMS, Lahore<br>
        <small>Photo: TokiSixskins, via Wikimedia Commons, enhanced by Gemini 3 Flash Image</small>
      </figcaption>
    </figure>
  </article>
</div>