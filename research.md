---
layout: default
title: Research
permalink: /research/
---

## Working Papers

<div class="paper">
  <div class="paper-title"><a href="https://drive.google.com/file/d/1bYOYcPh78m91IQhCZ0pspNzxWsyKpP1Z/view?usp=drive_link" target="_blank">Effects of the Minimum Wage on the Labor Market: New Evidence from State Wage Floors</a></div>
  <div class="paper-meta">with Paulo Vaz and Carlos Corseuil</div>
  <details>
    <summary>Abstract</summary>
    <p>This work investigates the effects of introducing a wage floor on labor market outcomes. Exploring a sample of pairs of neighboring municipalities that share a state border, we analyze the case of Paraná, which implemented the policy in 2006, using bordering municipalities in the states of Mato Grosso do Sul and Santa Catarina as controls. Employing the dynamic differences-in-differences strategy (also known as "Event-Study"), we find a positive and statistically significant effect of the policy on wages, as well as a negative effect on the probability of being unemployed at the end of the period. A possible mechanism guiding this result may come from the supply side of the market, with workers changing their employment behavior due to the wage increase. To test this hypothesis, estimations were made for the probability of a worker quitting and the probability of an employer firing them. Although not always statistically significant, we found negative and persistent effects on the likelihood of the employee leaving the job after the intervention, and more scattered effects on the probability of being fired. Alternative estimations controlling for observables were tested as a robustness check. These findings further indicate that this type of policy does not necessarily generate adverse effects on the level of employment.</p>
  </details>
  <details>
    <summary>Main results and descriptive statistics</summary>
    <figure>
      <a href="{{ '/assets/img/research/minwage-termination.png' | relative_url }}" target="_blank"><img src="{{ '/assets/img/research/minwage-termination.png' | relative_url }}" alt="Event study of the probability of termination at the end of the semester, 2003 to 2008"></a>
      <figcaption>Effect on the probability of termination at the end of the semester. Event study with individual and time fixed effects.</figcaption>
    </figure>
    <figure>
      <a href="{{ '/assets/img/research/minwage-earnings.png' | relative_url }}" target="_blank"><img src="{{ '/assets/img/research/minwage-earnings.png' | relative_url }}" alt="Event study of December remuneration, 2003 to 2008"></a>
      <figcaption>Effect on December remuneration. Event study with individual and time fixed effects and covariate controls.</figcaption>
    </figure>
    <figure>
      <a href="{{ '/assets/img/research/minwage-descriptives.png' | relative_url }}" target="_blank"><img src="{{ '/assets/img/research/minwage-descriptives.png' | relative_url }}" alt="Descriptive statistics of treatment and control workers at baseline, before and after the policy"></a>
      <figcaption>Descriptive statistics for treatment (Paraná) and control (bordering municipalities) workers: baseline, pre-policy and post-policy.</figcaption>
    </figure>
    <div class="table-scroll">
      <table>
        <caption>Sample construction</caption>
        <tr><th>Step</th><th>Observations after the step</th></tr>
        <tr><td>1. Private-sector jobs in RAIS, in occupations covered by the policy</td><td>Not reported</td></tr>
        <tr><td>2. Workers employed at baseline and earning below their wage floor</td><td>Not reported</td></tr>
        <tr><td>3. Drop workers with inconsistent observations or measurement errors</td><td>Not reported</td></tr>
        <tr><td>4. Jobs in Paraná border municipalities and their neighbors in Mato Grosso do Sul and Santa Catarina (pairs with São Paulo excluded)</td><td>17,167 workers (7,996 treated, 9,171 control); 206,004 worker-semesters in a balanced panel</td></tr>
      </table>
    </div>
  </details>
</div>

<div class="paper">
  <div class="paper-title"><a href="https://drive.google.com/file/d/1F7IBe0Shfsr-_YE2a7ROAmEBJPH1nrK8/view?usp=drive_link" target="_blank">Voting for Managers: Selection Methods in Public Schools</a></div>
  <div class="paper-meta">with Guilherme Cota, Andrea Flores and Marcos Salgado</div>
  <details>
    <summary>Abstract</summary>
    <p>This paper examines democratic elections as an alternative to political appointments for selecting school principals in Brazil, where 13.7 million public school students attend schools with elected principals. Using longitudinal data from 2007–2017 and a staggered difference-in-differences design, we exploit within-school variation from schools that switch selection methods over time. In schools adopting elections, management improves by 0.093 standard deviations within six years from the switch, while it deteriorates by 0.148 in schools abandoning elections for political appointment. This effect is driven less by who is hired than by who stays, as elections reduce turnover and tie replacement more closely to management. Merit-based selection also improves management relative to appointment, but the gains are smaller and relatively short-lived.</p>
  </details>
  <details>
    <summary>Main results and descriptive statistics</summary>
    <figure>
      <a href="{{ '/assets/img/research/voting-management.png' | relative_url }}" target="_blank"><img src="{{ '/assets/img/research/voting-management.png' | relative_url }}" alt="Event study of school management quality around changes in the principal selection method"></a>
      <figcaption>Management quality around changes in selection method (standard deviations). 95% confidence intervals, standard errors clustered by jurisdiction. Open circles are placebos; the cross is the reference period.</figcaption>
    </figure>
    <figure>
      <a href="{{ '/assets/img/research/voting-turnover.png' | relative_url }}" target="_blank"><img src="{{ '/assets/img/research/voting-turnover.png' | relative_url }}" alt="Event study of principal turnover around changes in the principal selection method"></a>
      <figcaption>Effect of changes in selection method on principal turnover (percentage points). 95% confidence intervals, standard errors clustered by jurisdiction. Open circles are placebos; the cross is the reference period.</figcaption>
    </figure>
    <figure class="narrow">
      <a href="{{ '/assets/img/research/voting-descriptives.png' | relative_url }}" target="_blank"><img src="{{ '/assets/img/research/voting-descriptives.png' | relative_url }}" alt="Pre-treatment characteristics of switching schools and never-switching comparison schools"></a>
      <figcaption>Means (standard deviations) before matching. Treated: schools switching method (Appt.→Elec. and Elec.→Appt.), measured before the first change. Comparison: schools that never switch (Always Appt. and Always Elec.), measured over all years.</figcaption>
    </figure>
    <div class="table-scroll">
      <table>
        <caption>Sample construction</caption>
        <tr><th>Step</th><th>Appointment → election</th><th>Election → appointment</th></tr>
        <tr><td>1. Public schools in the Prova Brasil panel, 2007–2017</td><td colspan="2">Not reported</td></tr>
        <tr><td>2. Keep schools whose first transition is between appointment and election, plus never-switchers (switching schools / never-switching schools)</td><td>6,811 / 22,893</td><td>4,713 / 5,345</td></tr>
        <tr><td>3. Keep switchers with management and selection method observed two years before the switch, and match them to eligible never-switchers (switchers / matched comparison schools)</td><td>3,571 / 2,897</td><td>2,733 / 1,865</td></tr>
      </table>
    </div>
  </details>
</div>

## Working Projects

<div class="paper">
  <div class="paper-title">Family Business: Political Clans and the Provision of Public Goods</div>
  <div class="paper-meta">with Arnóbio Chagas</div>
</div>

<div class="paper">
  <div class="paper-title">Metro Construction and Housing Prices: Evidence from Rio de Janeiro</div>
  <div class="paper-meta">with Sophie Mathes</div>
</div>

<div class="paper">
  <div class="paper-title">Wage Floors and Labor Market Power</div>
  <div class="paper-meta">with Marcelo Sant’Anna</div>
</div>
