---
title: 'Modeling Time-Varying Productivity and Its Applications in Physician Staffing in Emergency Departments'
date: 2021-03-12
author: Zhankun Sun
permalink: /posts/2021/03/PPH/
mathjax: true
tags:
  - Research
  - Covid-19
---

### Modeling Time-Varying Productivity and Its Applications in Physician Staffing in Emergency Departments

#### Stochastic modeling of a single physician
* $C(t)$: physician capacity;
  * time-dependent due to EOS effect
* Can we model it using a finite-time CTMC? Or, **is it necessary?**
* Arena: simulation

<img src="/Research/AveragePPH.webp" width="560" height="323">
<img src="/Research/Arena.webp" width="560" height="154" loading="lazy">
<img src="/Research/MD009.webp" width="560" height="294" loading="lazy">
<img src="/Research/MD009-32.webp" width="560" height="298" loading="lazy">


#### Statistical modeling (Poisson regression)
We can also apply statistical models to estimate the PPH: we can control MD ID, workload, learners, handovers taken, current number of patients signed up,

### Medical Literature
Wang, Biao, et al. "Physician shift behavior and its impact on service performances in an emergency department." 2013 Winter Simulations Conference (WSC). IEEE, 2013.

A plot from the above reference:


### Empirical plots
<img src="/Research/Shifts.webp" width="800" height="353" loading="lazy">
<img src="/Research/Arrival_PPH.webp" width="700" height="411" loading="lazy">
<img src="/Research/Dist_MD_activity.webp" width="500" height="291" loading="lazy">
<img src="/Research/MD_activity_6.webp" width="500" height="326" loading="lazy">
<img src="/Research/MD_activity_7.webp" width="500" height="327" loading="lazy">
<img src="/Research/MD_activity_FT.webp" width="500" height="310" loading="lazy">
<img src="/Research/MD_activity_8.webp" width="500" height="303" loading="lazy">


I updated the estimates of arrival rates and PPH. There are some days that the information system is down. Hence, the recorded data are probamatic. The following days are removed from the estimates:
2015-01-29, 2015-02-26, 2015-03-26, 2015-04-30, 2015-05-28, 2015-06-25, 2015-07-30

All of them are 12:00 am on Thursdays, hence, I believe this is the scheduled maintenance time. Correspondingly, only the shifts S13, S14, and S15 are affected.

#### Probability of another round of reassess
<img src="/Research/R_probability.webp" width="500" height="312" loading="lazy">

Hence, the probability of going another round of test is 33.95%, i.e., 1/3.
