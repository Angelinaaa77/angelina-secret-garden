---
title: 'Projects'
description: 'Selected work by Angelina Huang in quantitative finance, machine learning, motion forecasting, and research prototypes.'
updated: 2026-12-09
---

How do you tell a useful signal from a convincing result? These projects approach that question through market models, motion forecasting, controlled learning experiments, and corporate disclosures.

## Quant & Markets

<div class="recruiter-resources">
  <article class="recruiter-resource">
    <p class="resource-index">Asset pricing</p>
    <h3>CAPM: Market beta for 10 U.S. stocks</h3>
    <p>When the market moves 1%, how much does each stock move? Across 10 stocks from 10 sectors, Johnson &amp; Johnson moved about half as much and Apple about 1.2 times as much, and that sensitivity (beta) jumped during crises.</p>
    <p><a href="https://github.com/Angelinaaa77/No-Free-Alpha/tree/main/capm_project">Read the CAPM study</a></p>
  </article>
  <article class="recruiter-resource">
    <p class="resource-index">Volatility and risk</p>
    <h3>GARCH: Equity volatility and value at risk</h3>
    <p>Markets swing between calm and stormy stretches. Can a model forecast how stormy tomorrow will be? Across four global indices, bad news raised volatility far more than good news, and only the model built for lopsided, extreme days passed all eight out-of-sample risk tests.</p>
    <p><a href="https://github.com/Angelinaaa77/No-Free-Alpha/tree/main/garch_project">Read the GARCH study</a></p>
  </article>
  <article class="recruiter-resource">
    <p class="resource-index">Statistical arbitrage</p>
    <h3>Pairs trading with cointegration</h3>
    <p>Think Coke and Pepsi: two similar stocks drift apart, so bet that they snap back together. On S&amp;P 500 stocks this classic trade barely worked in 2002–2014 (Sharpe 0.08) and lost money in 2015–2025 (−0.47 after costs), because most “matched” pairs were statistical flukes.</p>
    <p><a href="https://github.com/Angelinaaa77/No-Free-Alpha/tree/main/pairs_trading_project">Read the pairs trading project</a></p>
  </article>
  <article class="recruiter-resource">
    <p class="resource-index">Credit risk modeling</p>
    <h3>Gradient boosting for credit risk</h3>
    <p>Which loan applicants will fail to pay back? Trained on 300,000 real applications, the final model ranks a random defaulter as riskier than a random good borrower about 80% of the time (AUC 0.7976). Better information about past borrowing helped more than fancier algorithms.</p>
    <p><a href="https://github.com/Angelinaaa77/No-Free-Alpha/tree/main/gradient_boosting_project">Read the gradient boosting project</a></p>
  </article>
  <article class="recruiter-resource">
    <p class="resource-index">Factor models</p>
    <h3>Fama-French factor models</h3>
    <p>Rebuilt the classic models of why some stocks earn more than others, then tried to invent better ones. The best new factor looked great on 2011–2018 data (Sharpe 0.93) but faded to 0.13 afterwards, and using today’s S&amp;P 500 list instead of the historical one would have inflated returns from 13.6% to 17.5% a year.</p>
    <p><a href="https://github.com/Angelinaaa77/No-Free-Alpha/tree/main/fama_french_project">Read the Fama French project</a></p>
  </article>
</div>

## Machine Learning

<div class="recruiter-resources">
  <article class="recruiter-resource">
    <p class="resource-index">Supervised learning</p>
    <h3>Neural Network Backpropagation</h3>
    <p>Taught a computer to read handwritten digits, writing every step of the learning by hand in NumPy instead of using a library. It reads 92% of unseen digits correctly, and testing eight learning speeds showed that learning too slowly or too fast both hurt.</p>
    <p><a href="https://github.com/Angelinaaa77/Neural-Network-Backpropagation#readme">See the learning-rate experiment</a></p>
  </article>
  <article class="recruiter-resource">
    <p class="resource-index">Transformers</p>
    <h3>GPT-2 from Scratch</h3>
    <p>Rebuilt GPT-2, an early ancestor of the models behind ChatGPT, in plain NumPy and matched the official model’s output. Then found its “copycat” attention heads: shown a random sequence twice, it goes from guessing to confidently predicting the second copy (loss 12.70 → 0.40).</p>
    <p><a href="https://github.com/Angelinaaa77/GPT2-from-scratch#readme">See the implementation and tests</a></p>
  </article>
  <article class="recruiter-resource">
    <p class="resource-index">Reinforcement learning</p>
    <h3>Q-learning and SARSA in GridWorld</h3>
    <p>Two agents learn to cross a grid with a pit in it. Both find the shortest six-step path, but SARSA, which accounts for its own random slips, keeps a safer distance from the pit than the bolder Q-learning.</p>
    <p><a href="https://github.com/Angelinaaa77/Q-learning-SARSA-GridWorld#readme">Compare the policies and value maps</a></p>
  </article>
  <article class="recruiter-resource">
    <p class="resource-index">Reinforcement learning</p>
    <h3>Q-learning in Othello</h3>
    <p>An Othello player that learned by playing thousands of games against itself, with no strategy programmed in. It worked out on its own that corners are the most valuable squares, the same rule human experts use, and beats a greedy opponent 91% of the time.</p>
    <p><a href="https://github.com/Angelinaaa77/Q-Learning-Othello#readme">See the self-play experiments</a></p>
  </article>
  <article class="recruiter-resource">
    <p class="resource-index">Group project</p>
    <h3>Joint Motion Forecasting</h3>
    <p>Given how a person has just moved, predict what their body does next. Our group trained a forecasting model on motion-capture recordings that track 22 joints at 30 frames per second. Try it in the live demo.</p>
    <p><a class="demo-key" href="https://jointcast-live-demo.vercel.app" aria-label="Open the Joint Motion Forecasting live demo">DEMO <span aria-hidden="true">↗</span></a></p>
    <p><a href="https://github.com/mahima129/mahima-bac-group">View the public repository</a></p>
  </article>
</div>

## Research Prototypes

<div class="recruiter-resources">
  <article class="recruiter-resource">
    <p class="resource-index">Financial text analysis</p>
    <h3>HackMIT Greenwash Audit</h3>
    <p>Companies love to say “carbon neutral”. This prototype, documented as TextQuant, flags green claims that can’t actually be checked because they leave out what is covered, the starting point, or how it was measured. It compares simple rules, statistics and a language model at catching them.</p>
    <p><a href="https://github.com/Angelinaaa77/hackmit-greenwash-audit#readme">Read the prototype’s methodology</a></p>
  </article>
</div>
