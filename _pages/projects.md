---
layout: archive
title: "Projects"
permalink: /research/
author_profile: true
redirect_from:
  - /projects/
---

<p class="research-page-intro">My research explores how robots can perform long-horizon contact-rich manipulation tasks efficiently and robustly in complex human-centered environments. I approach this problem through three connected directions: efficient long-horizon manipulation, robust contact-rich manipulation, and adaptive robot learning.</p>

<section class="research-page-section research-page-section--efficiency" aria-labelledby="research-efficiency">
  <span class="research-page-kicker">01 · EFFICIENCY</span>
  <h2 id="research-efficiency">Efficient Long-Horizon Manipulation</h2>
  <p class="research-page-section-intro">I develop learning-guided planning methods that extract reusable task structure, decompose complex problems, and support efficient execution and replanning.</p>

  <div class="research-project-list">
    <article class="research-project-card">
      <a class="research-project-image" href="https://sites.google.com/view/learn2decompose?usp=sharing" target="_blank" rel="noopener noreferrer" aria-label="Open the Learn2Decompose project website">
        <img src="{{ '/images/learn2decompose.jpg' | relative_url }}" alt="Learn2Decompose multi-object manipulation planning overview" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Learn2Decompose</h3>
        <p>Long-horizon multi-object manipulation creates large and difficult planning problems. Learn2Decompose mines reusable subgoal structures from demonstrations, learns scene-to-subgoal distances with graph neural networks, and parallelizes planning across object subsets. The method was evaluated in multi-object manipulation and kitchen domains.</p>
        <p class="research-project-contribution"><strong>Role: Project lead</strong> — led the project end to end, including problem formulation, method development, implementation, experimental evaluation, and manuscript preparation.</p>
        <p class="research-project-links">
          <a href="https://arxiv.org/pdf/2408.06843v4" target="_blank" rel="noopener noreferrer">Paper</a>
          <a href="https://sites.google.com/view/learn2decompose?usp=sharing" target="_blank" rel="noopener noreferrer">Project</a>
        </p>
      </div>
    </article>

    <article class="research-project-card">
      <a class="research-project-image" href="https://sites.google.com/view/logic-lfd/" target="_blank" rel="noopener noreferrer" aria-label="Open the Logic-LfD project website">
        <img src="{{ '/images/logic_lfd.jpg' | relative_url }}" alt="Logic-LfD multi-step manipulation learning and planning overview" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Logic-LfD</h3>
        <p>Logic-LfD learns reusable task logic from limited demonstrations and combines it with optimal-control motion skills and reactive task and motion planning. It supports generalization and replanning under disturbances during multi-step manipulation tasks, including real-robot block-manipulation experiments.</p>
        <p class="research-project-contribution"><strong>Role: Project lead</strong> — led the project end to end, including problem formulation, method development, implementation, experimental evaluation, and manuscript preparation.</p>
        <p class="research-project-links">
          <a href="https://ieeexplore.ieee.org/abstract/document/10569055" target="_blank" rel="noopener noreferrer">Paper</a>
          <a href="https://sites.google.com/view/logic-lfd/" target="_blank" rel="noopener noreferrer">Project</a>
          <a href="https://github.com/ollieyzhang/Logic-LfD" target="_blank" rel="noopener noreferrer">Code</a>
        </p>
      </div>
    </article>
  </div>
</section>

<section class="research-page-section research-page-section--robustness" aria-labelledby="research-robustness">
  <span class="research-page-kicker">02 · ROBUSTNESS</span>
  <h2 id="research-robustness">Robust Contact-Rich Manipulation</h2>
  <p class="research-page-section-intro">I investigate how geometry, whole-arm contact, caging, and compliant interaction can make manipulation robust to disturbances and model mismatch.</p>

  <div class="research-project-list">
    <article class="research-project-card research-project-card--featured">
      <a class="research-project-image" href="https://sites.google.com/view/piec4wam?usp=sharing" target="_blank" rel="noopener noreferrer" aria-label="Open the Physics-Informed Eikonal Caging project website">
        <img src="{{ '/images/piec4wam.png' | relative_url }}" alt="Physics-Informed Eikonal Caging whole-arm manipulation overview" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Physics-Informed Eikonal Caging for Whole-Arm Manipulation Planning</h3>
        <p>This work formulates caging as a minimum-time object-escape problem and learns Eikonal time fields with physics-informed neural networks. The learned fields guide whole-arm configuration and trajectory planning toward manipulation strategies that remain robust under disturbances and variations in dynamics, geometry, and friction.</p>
        <p class="research-project-contribution"><strong>Role: Project lead</strong> — led the project end to end, including problem formulation, method development, implementation, experimental evaluation, and manuscript preparation.</p>
        <p class="research-project-links">
          <a href="https://arxiv.org/pdf/2606.22143" target="_blank" rel="noopener noreferrer">Paper</a>
          <a href="https://sites.google.com/view/piec4wam?usp=sharing" target="_blank" rel="noopener noreferrer">Project</a>
          <a href="https://youtu.be/UwrkJNOqcno?si=TH8WY619j1b3o_g0" target="_blank" rel="noopener noreferrer">Video</a>
        </p>
      </div>
    </article>

    <article class="research-project-card">
      <a class="research-project-image" href="https://sites.google.com/view/robust-tool-use/" target="_blank" rel="noopener noreferrer" aria-label="Open the Robustness-Aware Tool Selection project website">
        <img src="{{ '/images/tool-selection.jpg' | relative_url }}" alt="Robustness-aware tool selection and manipulation planning setup" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Robustness-Aware Tool Selection and Manipulation Planning</h3>
        <p>This work jointly reasons about tool geometry and robot configuration for robust tool-use manipulation. Learned energy-informed guidance supports planning under geometric constraints and task variations.</p>
        <p class="research-project-contribution"><strong>Role: Co-lead</strong> — contributed to the robustness-aware planning formulation, method development, and experimental evaluation.</p>
        <p class="research-project-links">
          <a href="https://arxiv.org/pdf/2506.03362" target="_blank" rel="noopener noreferrer">Paper</a>
          <a href="https://sites.google.com/view/robust-tool-use/" target="_blank" rel="noopener noreferrer">Project</a>
          <a href="https://www.youtube.com/watch?v=9AscO-jRgrY&amp;t=6s" target="_blank" rel="noopener noreferrer">Video</a>
        </p>
      </div>
    </article>

    <article class="research-project-card">
      <a class="research-project-image" href="https://sites.google.com/view/lrdf" target="_blank" rel="noopener noreferrer" aria-label="Open the Robot Distance Fields project website">
        <img src="{{ '/images/RDF.png' | relative_url }}" alt="Robot geometry represented as distance fields for whole-body manipulation" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Robot Distance Fields</h3>
        <p>Robot Distance Fields provide a kinematics-aware implicit representation of robot geometry for efficient distance and gradient queries. The representation supports applications including dual-arm collision avoidance and whole-arm manipulation of large objects.</p>
        <p class="research-project-contribution"><strong>Role: Contributor</strong> — developed and evaluated the dual-arm self-collision-avoidance application in both simulation and real world.</p>
        <p class="research-project-links">
          <a href="https://arxiv.org/pdf/2307.00533" target="_blank" rel="noopener noreferrer">Paper</a>
          <a href="https://sites.google.com/view/lrdf" target="_blank" rel="noopener noreferrer">Project</a>
          <a href="https://github.com/yimingli1998/RDF" target="_blank" rel="noopener noreferrer">Code</a>
        </p>
      </div>
    </article>
  </div>
</section>

<section class="research-page-section research-page-section--adaptation" aria-labelledby="research-adaptation">
  <span class="research-page-kicker">03 · ADAPTATION</span>
  <h2 id="research-adaptation">Adaptive Robot Learning</h2>
  <p class="research-page-section-intro">I use imitation learning, reinforcement learning, and Sim2Real techniques to adapt manipulation and locomotion policies for deployment on physical robots.</p>

  <div class="research-project-list">
    <article class="research-project-card research-project-card--featured" id="tri-online-rl">
      <a class="research-project-image" href="{{ '/images/tri-car-part-assembly.gif' | relative_url }}" aria-label="View the Toyota Research Institute car-part assembly experiment">
        <img src="{{ '/images/tri-car-part-assembly.gif' | relative_url }}" alt="Live wrist-camera views and online success prediction during car-part assembly at Toyota Research Institute" width="400" height="376" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Online Reinforcement Learning for Reliable Car Part Assembly</h3>
        <p>This project develops an online reinforcement learning framework for millimeter-level car-part insertion on a mobile manipulator. Compliant control reduces contact forces and improves magnetic grasp stability. We evaluated multimodal sensing configurations for accurate and responsive success prediction and built an automated online RL pipeline for reliable training, achieving successful insertion behaviors across three distinct car-part surfaces with approximately one hour of on-robot learning.</p>
        <p class="research-project-contribution"><strong>Role: Robotics Research Intern at TRI</strong> — led the development and deployment of the online RL pipeline.</p>
      </div>
    </article>

    <article class="research-project-card">
      <a class="research-project-image" href="https://sites.google.com/view/deepmimic?usp=sharing" target="_blank" rel="noopener noreferrer" aria-label="Open the Quadruped Locomotion Sim2Real project website">
        <img src="{{ '/images/tencent-locomotion.gif' | relative_url }}" alt="Simulated and real quadruped locomotion comparison at Tencent Robotics X" width="440" height="300" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Quadruped Locomotion Sim2Real — Tencent Robotics X</h3>
        <p>This project investigated policy architectures and simulation factors affecting the robustness and generalization of animal-inspired locomotion policies. The learned behaviors were transferred from simulation to a custom-built quadruped robot.</p>
        <p class="research-project-contribution"><strong>Role: Main contributor to Sim2Real transfer</strong> — investigated simulation and policy factors and conducted the real-robot transfer experiments.</p>
        <p class="research-project-links">
          <a href="https://sites.google.com/view/deepmimic?usp=sharing" target="_blank" rel="noopener noreferrer">Project</a>
        </p>
      </div>
    </article>

    <article class="research-project-card">
      <a class="research-project-image" href="{{ '/projects/projects-1/' | relative_url }}" aria-label="Open the residual reinforcement learning project page">
        <img src="{{ '/images/optimal_vic.svg' | relative_url }}" alt="Residual reinforcement learning framework for compliant manipulation" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Residual Reinforcement Learning for Compliant Manipulation</h3>
        <p>This project combines a demonstrated nominal manipulation skill with a reinforcement-learning residual for contact-rich tasks. Variable impedance control and constrained policy improvement support compliant interaction, with deployment on a real Franka robot for assembly.</p>
        <p class="research-project-contribution"><strong>Role: Project lead</strong> — developed and deployed the residual-learning framework and real-robot experiments.</p>
        <p class="research-project-links">
          <a href="{{ '/projects/projects-1/' | relative_url }}">Project</a>
        </p>
      </div>
    </article>

    <article class="research-project-card">
      <a class="research-project-image" href="{{ '/projects/projects-3/' | relative_url }}" aria-label="Open the variable-impedance manipulation skill learning project page">
        <img src="{{ '/images/vic_lfd.png' | relative_url }}" alt="Variable-impedance manipulation skill learning from human demonstrations" loading="lazy" decoding="async">
      </a>
      <div class="research-project-body">
        <h3>Variable-Impedance Manipulation Skill Learning</h3>
        <p>This work learns variable-impedance manipulation skills from multimodal human demonstrations, combining motion and interaction information to reproduce and generalize compliant behaviors.</p>
        <p class="research-project-contribution"><strong>Role: Project lead</strong> — led the project end to end, including problem formulation, method development, implementation, experimental evaluation, and manuscript preparation.</p>
        <p class="research-project-links">
          <a href="https://ieeexplore.ieee.org/abstract/document/9863389" target="_blank" rel="noopener noreferrer">Paper</a>
          <a href="{{ '/projects/projects-3/' | relative_url }}">Project</a>
        </p>
      </div>
    </article>

  </div>
</section>
