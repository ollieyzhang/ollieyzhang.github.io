---
permalink: /
title: "Efficient and Robust Robot Manipulation"
excerpt: "Planning and learning for long-horizon, contact-rich robot manipulation."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<p class="homepage-lead">I develop planning and learning methods that enable robots to perform long-horizon, contact-rich manipulation tasks efficiently and reliably in human-centered environments.</p>

<p class="homepage-bio">I am a Ph.D. candidate at <a href="https://www.epfl.ch/">EPFL</a> and a researcher at <a href="https://www.idiap.ch/en">Idiap</a>, advised by <a href="https://people.epfl.ch/colin.jones">Prof. Colin Jones</a> and <a href="https://calinon.ch/index.htm">Dr. Sylvain Calinon</a>. My research combines task and motion planning, trajectory optimization, contact reasoning, compliant control, and robot learning. My industrial research experience also includes online reinforcement learning deployment at Toyota Research Institute and Sim2Real research at Tencent Robotics X.</p>

<section class="homepage-section" aria-labelledby="research-directions">
  <h2 id="research-directions">Research</h2>
  <div class="research-direction-grid">
    <article class="research-direction-card research-direction-card--efficiency">
      <span class="homepage-card-kicker">01 · EFFICIENCY</span>
      <h3>Efficient Long-Horizon Manipulation</h3>
      <p>Learning task structure and decomposing complex multi-object manipulation problems for efficient planning, execution, and replanning.</p>
    </article>
    <article class="research-direction-card research-direction-card--robustness">
      <span class="homepage-card-kicker">02 · ROBUSTNESS</span>
      <h3>Robust Contact-Rich Manipulation</h3>
      <p>Exploiting geometry, whole-arm contact, caging, and compliant interaction to achieve robustness against disturbances and model mismatch.</p>
    </article>
    <article class="research-direction-card research-direction-card--adaptation">
      <span class="homepage-card-kicker">03 · ADAPTATION</span>
      <h3>Adaptive Robot Learning</h3>
      <p>Using reinforcement learning (online RL and Sim2Real transfer) to adapt engineered behaviors or behaviors learned through imitation into more effective manipulation policies, with a focus on online adaptation and reliable deployment on physical robots.</p>
    </article>
  </div>
</section>

<section class="homepage-section" aria-labelledby="representative-projects">
  <h2 id="representative-projects">Representative Projects</h2>
  <p class="homepage-section-intro">Each project below illustrates one of the research directions above in practice.</p>
  <div class="homepage-project-grid">
    <article class="homepage-project-card homepage-project-card--efficiency">
      <a class="homepage-project-image" href="https://sites.google.com/view/learn2decompose?usp=sharing" aria-label="Open the Learn2Decompose project website">
        <img src="{{ '/images/learn2decompose.jpg' | relative_url }}" alt="Learn2Decompose multi-object manipulation planning overview" width="1388" height="1434" loading="lazy" decoding="async">
      </a>
      <div class="homepage-project-body">
        <span class="homepage-card-kicker">01 · EFFICIENCY</span>
        <h3>Learn2Decompose</h3>
        <p>Learning task structure, subgoal distances, and problem decompositions to accelerate sequential multi-object manipulation planning.</p>
        <p class="homepage-project-links"><a href="https://arxiv.org/pdf/2408.06843v4">Paper</a><span aria-hidden="true"> · </span><a href="https://sites.google.com/view/learn2decompose?usp=sharing">Project</a></p>
      </div>
    </article>

    <article class="homepage-project-card homepage-project-card--robustness">
      <a class="homepage-project-image" href="https://sites.google.com/view/piec4wam?usp=sharing" aria-label="Open the Physics-Informed Eikonal Caging project website">
        <img src="{{ '/images/piec4wam.png' | relative_url }}" alt="Physics-Informed Eikonal Caging whole-arm manipulation overview" width="2871" height="1614" loading="lazy" decoding="async">
      </a>
      <div class="homepage-project-body">
        <span class="homepage-card-kicker">02 · ROBUSTNESS</span>
        <h3>Physics-Informed Eikonal Caging</h3>
        <p>Planning whole-arm manipulation strategies that exploit whole-arm geometrical caging to remain robust under disturbances and model mismatch.</p>
        <p class="homepage-project-links"><a href="https://arxiv.org/pdf/2606.22143">Paper</a><span aria-hidden="true"> · </span><a href="https://sites.google.com/view/piec4wam?usp=sharing">Project</a><span aria-hidden="true"> · </span><a href="https://youtu.be/UwrkJNOqcno?si=TH8WY619j1b3o_g0">Video</a></p>
      </div>
    </article>

    <article class="homepage-project-card homepage-project-card--adaptation">
      <a class="homepage-project-image" href="{{ '/research/' | relative_url }}#tri-online-rl" aria-label="Read about online reinforcement learning at Toyota Research Institute">
        <img src="{{ '/images/tri-car-part-assembly.gif' | relative_url }}" alt="Live wrist-camera views and online success prediction during car-part assembly at Toyota Research Institute" width="400" height="376" loading="lazy" decoding="async">
      </a>
      <div class="homepage-project-body">
        <span class="homepage-card-kicker">03 · ADAPTATION</span>
        <h3>Online Reinforcement Learning for Reliable Car Part Assembly</h3>
        <p>Developed a human-in-the-loop online RL pipeline on a customized mobile dual-arm platform, using multimodal sensor feedback to learn efficient and robust car-part insertion behaviors.</p>
      </div>
    </article>
  </div>
</section>

<section class="homepage-section" aria-labelledby="selected-publications">
  <h2 id="selected-publications">Selected Publications</h2>
  <p class="homepage-section-intro">A complete list is available on the <a href="{{ '/publications/' | relative_url }}">Publications page</a>.</p>
  <ol class="homepage-publication-list">
    <li>
      <strong>Physics-Informed Eikonal Caging for Whole-Arm Manipulation Planning.</strong><br>
      <strong>Yan Zhang</strong>, Yiming Li, Yifei Dong, Florian T. Pokorny, Sylvain Calinon. arXiv preprint, 2026.
      <span class="homepage-publication-links"><a href="https://arxiv.org/pdf/2606.22143">Paper</a> · <a href="https://sites.google.com/view/piec4wam?usp=sharing">Project</a> · <a href="https://youtu.be/UwrkJNOqcno?si=TH8WY619j1b3o_g0">Video</a></span>
    </li>
    <li>
      <strong>Learn2Decompose: Learning Problem Decomposition for Efficient Sequential Multi-object Manipulation Planning.</strong><br>
      <strong>Yan Zhang</strong>, Teng Xue, Amirreza Razmjoo, Sylvain Calinon. IEEE RA-L, 2025. <strong>ICRA 2026 Oral.</strong>
      <span class="homepage-publication-links"><a href="https://arxiv.org/pdf/2408.06843v4">Paper</a> · <a href="https://sites.google.com/view/learn2decompose?usp=sharing">Project</a></span>
    </li>
    <li>
      <strong>Logic Learning from Demonstrations for Multi-step Manipulation Tasks in Dynamic Environments.</strong><br>
      <strong>Yan Zhang</strong>, Teng Xue*, Amirreza Razmjoo*, Sylvain Calinon. IEEE RA-L, 2024.
      <span class="homepage-publication-links"><a href="https://ieeexplore.ieee.org/abstract/document/10569055">Paper</a> · <a href="https://sites.google.com/view/logic-lfd/">Project</a> · <a href="https://github.com/ollieyzhang/Logic-LfD">Code</a></span>
    </li>
    <li>
      <strong>Robustness-Aware Tool Selection and Manipulation Planning with Learned Energy-Informed Guidance.</strong><br>
      Yifei Dong*, <strong>Yan Zhang*</strong>, Sylvain Calinon, Florian T. Pokorny. IEEE ICRA, 2026.
      <span class="homepage-publication-links"><a href="https://arxiv.org/pdf/2506.03362">Paper</a> · <a href="https://sites.google.com/view/robust-tool-use/">Project</a> · <a href="https://www.youtube.com/watch?v=9AscO-jRgrY&amp;t=6s">Video</a></span>
    </li>
    <li>
      <strong>Representing Robot Geometry as Distance Fields: Applications to Whole-body Manipulation.</strong><br>
      Yiming Li, <strong>Yan Zhang</strong>, Amirreza Razmjoo, Sylvain Calinon. IEEE ICRA, 2024.
      <span class="homepage-publication-links"><a href="https://arxiv.org/pdf/2307.00533">Paper</a> · <a href="https://sites.google.com/view/lrdf">Project</a> · <a href="https://github.com/yimingli1998/RDF">Code</a></span>
    </li>
  </ol>
</section>

<section class="homepage-section" aria-labelledby="recent-news">
  <h2 id="recent-news">Recent News</h2>
  <ul class="homepage-news-list">
    <li><time datetime="2026-06">2026.06</time><span>Presented <a href="https://arxiv.org/pdf/2408.06843v4">Learn2Decompose</a> as an oral at ICRA 2026.</span></li>
    <li><time datetime="2026-06">2026.06</time><span>Started a robotics internship with the Mobile Manipulation team at Toyota Research Institute.</span></li>
    <li><time datetime="2026-06">2026.06</time><span>Released <a href="https://arxiv.org/pdf/2606.22143">Physics-Informed Eikonal Caging</a> as an arXiv preprint.</span></li>
    <li><time datetime="2026-01">2026.01</time><span><a href="https://arxiv.org/pdf/2506.03362">Robustness-Aware Tool Selection and Manipulation Planning</a> was accepted to ICRA 2026.</span></li>
    <li><time datetime="2025-10">2025.10</time><span><a href="https://arxiv.org/pdf/2408.06843v4">Learn2Decompose</a> was accepted to IEEE RA-L.</span></li>
  </ul>
</section>

<section class="homepage-section" aria-labelledby="beyond-robotics">
  <h2 id="beyond-robotics">Beyond Robotics</h2>
  <p>Outside robotics, I enjoy tennis, skiing, and fishing. I have recently started learning about traditional Chinese medicine and am broadly curious about nature and the universe. I am also a proud cat dad.</p>
</section>
