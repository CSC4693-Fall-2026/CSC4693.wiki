# CSU Pay Schedules

## How Pay Schedules Work

## Matching Pay Categories to the Data

Matched on scraped title and transparent california job title. Job title was matched on first, usually this was Instructional Faculty which fell into the Class title Instructional Faculty AY but within that class title there were different ranges for Instructor, Assistant Professor, Associate Professor, and Professor. Once job title was matched to class title, the scraped title was used to determine the range title. One issue with this is that all Lecturers just had lecturer in their name but a lecturer could fall into class A, B, C, or D. I arbitrarily selected class A for all lecturers which is the lowest salary range. 

Most CSU's had above a 90% match rate. However, CSU LA had just a 24.5% match rate. This was because most people in the CSU LA dataset have a scraped title that does not specify their rank so they could not be matched to a range title.

| Assigned range | CSU records | % of all records |
|---|---:|---:|
| A | 4,119 | 37.24% |
| Professor | 3,365 | 30.42% |
| Associate Professor | 1,615 | 14.60% |
| Assistant Professor | 1,197 | 10.82% |
| Unmatched | 375 | 3.39% |
| Instructor | 305 | 2.76% |
| Matched, blank range title | 84 | 0.76% |
| **Total** | **11,060** | **100.00%** |

Percentages use all 2024 CSU records, including unmatched records.
Individual percentages may not sum to 100% due to rounding.

## How schedules can inform our data

<img width="1630" height="787" alt="professorgraph" src="https://github.com/user-attachments/assets/fe45f6cc-8a4b-4eea-9050-c71984e284b1" />
<img width="1630" height="787" alt="associategraph" src="https://github.com/user-attachments/assets/3d1d2343-b2e3-4a37-8687-8d147ba7e398" />
<img width="1630" height="787" alt="assistantgraph" src="https://github.com/user-attachments/assets/ad183296-185e-4dc9-a56d-a93b11aaf0c3" />
<img width="1630" height="787" alt="lecturergraph" src="https://github.com/user-attachments/assets/c3c2443c-1c85-4676-bf23-91808165e7e4" />
<img width="1630" height="787" alt="instructorgraph" src="https://github.com/user-attachments/assets/28b05f06-0061-4b21-8e83-b9bc67326c46" />

# Modeling

## Choice of Model: Bayesian Hierarchical Regression

* Our goal with this model was to estimate the mean, median, and variance of total faculty compensation across our 10 predefined academic buckets, both at the university and systemwide level.
* A primary challenge with this data is an uneven distribution of faculty observations across university-bucket combinations, meaning independent static calculations can be unreliable when relatively few estimates are available.
* In Bayesian hierarchical regression, partial pooling is supported, which allows sparsely represented groups to borrow information from broader university and bucket patterns. This is opposed to typical regression methods with independent group coefficients. 
* Additionally, this method allows for some more robust quantifications of model quality.

## Model Selected

* Bayesian Hierarchical Lognormal Model with total annual pay as the dependent variable
* The model assumes that the logarithm of total compensation is normally distributed when conditioned on the faculty members' job classification, university, and academic bucket.

**Likelihood:**

$$
\log(T_i) \sim \mathcal{N}(\mu_i, \sigma^2)
$$

**Expected log compensation:**

$$
\mu_i = \beta_0 + \beta_{\text{job}(i)} + \alpha_{\text{university}(i)} + \gamma_{\text{discipline}(i)} + \delta_{\text{university}(i),\text{discipline}(i)}
$$

Where:

- $T_i$: Individual total annual compensation.
- $\beta_0$: Overall baseline log compensation.
- $\beta_{\text{job}}$: Effect of employment classification.
- $\alpha_{\text{university}}$: University-specific effect.
- $\gamma_{\text{discipline}}$: Academic discipline effect.
- $\delta_{\text{university,discipline}}$: University–discipline interaction.
- $\sigma^2$: Residual variance in log compensation.

* Hierarchical priors are assigned to university, discipline, and interaction effects, enabling **partial pooling** across groups. This allows sparsely represented university–discipline combinations to benefit from broader compensation patterns.

* The lognormal likelihood was selected to accommodate positive, potentially right-skewed compensation data. The initial model assumes a common residual variance across all faculty classifications and disciplines.

## Fitting

* Implemented in PyMC with posterior inference using the No-U-Turn Sampler, a variant of Hamiltonian Monte Carlo.
* Fit on a dataset of 2024 joined faculty records.
* During fitting, the model jointly estimates the overall compensation baseline and the effects of the various conditions. 
* Posterior samples were used to estimate compensation distributions for each university-bucket combination. 

## Results

### Model Convergence

* The model successfully converged across four sampling chains, with a maximum R-hat of 1.003, effective sample sizes above 400, and zero divergences. * These results indicate reliable posterior sampling, although convergence does not guarantee model accuracy.

### Posterior Predictive Checks

* Posterior predictive checks revealed substantial differences between observed and simulated compensation distributions. Across all 10 academic buckets, observed means, medians, variances, and upper percentiles fell outside their respective 95% predictive intervals.

For Engineering:

| Statistic | Observed | Simulated |
|---|---:|---:|
| Mean | $111,942 | $131,560 |
| Median | $121,385 | $94,109 |
| 99th Percentile | $206,631 | $617,260 |

* The model overestimated upper-tail compensation while underestimating median pay, suggesting that the current lognormal specification does not adequately represent the observed distributions.

### Held-Out Evaluation

* A separate model was trained on 8,438 records and evaluated against 2,122 held-out records.

| Metric | Result |
|---|---:|
| Mean Absolute Error | $29,378 |
| 50% Predictive Interval Coverage | 66.4% |
| 95% Predictive Interval Coverage | 95.7% |
| Average 95% Interval Width | $338,712 |

* Although 95% interval coverage was close to its nominal target, the intervals were extremely wide, indicating limited predictive precision.

### Compensation Estimates and Limitations

* The model estimated that Engineering faculty earned an average of $29,504 more than Humanities faculty (95% credible interval: $20,796–$38,578). However, this difference reflects the observed faculty composition and should be interpreted cautiously given the model's poor posterior predictive fit.
* One potential limitation is that we assume that all jobs have the same residual variance in log compensation; we could instead allow this \sigma^2 to differ by job.
