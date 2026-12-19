# Team Familiarity and Diversity in the Film Industry

> Research question: How do team familiarity and member diversity influence team performance in the film industry?

## Table of Contents

- [Executive Summary](#executive-summary)
- [Introduction](#introduction)
- [Research Question](#research-question)
- [Methods](#methods)
- [Analytical Steps](#analytical-steps)
- [Results](#results)
- [Discussion and Recommendations](#discussion-and-recommendations)
- [Conclusion](#conclusion)
- [Limitations](#limitations)
- [Next Steps](#next-steps)

## Executive Summary

### Key findings

1. **Familiarity helps performance, but only up to a point.** Teams perform better as members get to know each other, peaking at roughly 0.6 SD above average familiarity. Beyond that point, performance starts to decline.
2. **Diversity in professional background and nationality is linked to lower performance.** A team that is 1 SD more diverse in professional background is rated about 0.085 points lower, and about 0.04 points lower for nationality. Gender diversity shows no clear effect.
3. **Familiarity reduces the cost of professional-background diversity, but not nationality diversity.** As teams get to know each other, the penalty for background diversity shrinks and is roughly offset at about 1.3 SD above average familiarity. For nationality diversity, the penalty does not shrink with familiarity.

### Recommendations

1. **Build diverse teams and invest in team bonding.** Bring together members from diverse professional backgrounds, while providing opportunities for them to build familiarity and develop effective working relationships.
2. **Refresh established teams to prevent stagnation.** Long-standing teams may become less effective over time. Consider gradually introducing new members to bring fresh perspectives, while allowing sufficient time for them to integrate into the team.

## Introduction

In creative industries such as film, advertising, and design, team performance depends on both effective collaboration and the ability to generate original ideas, challenge existing assumptions, and think critically.

- Team familiarity can improve trust, communication, and coordination, but excessive familiarity may also lead to groupthink.
- Team diversity can introduce different perspectives and stimulate creativity, while potentially increasing coordination and communication challenges.

These competing effects raise an important question: how do team familiarity and diversity individually and jointly shape team performance in creative industries? Understanding these relationships can help organizations build teams that balance effective collaboration with creativity and innovation.

## Research Question

- How does prior collaboration experience among team members relate to team performance?
- How does the diversity of team members' backgrounds relate to team performance?
- Does the interaction between team familiarity and diversity have an additional effect on team performance?

## Methods

### Data collection overview

Each film is treated as a project team with a measurable outcome. Team members are the principal cast and crew credited on the film. The data come from the [IMDb Non-Commercial Datasets](https://datasets.imdbws.com/) ([documentation](https://developer.imdb.com/non-commercial-datasets)), which are free for personal and non-commercial use. Person-level gender and nationality are added from the Wikipedia API and, where still missing, inferred from names.

### Data sources

| Source | Content | Use in this study |
| --- | --- | --- |
| `title.basics` | Title type, release year, runtime, genres | Select feature films and their release years |
| `title.principals` | Principal cast and crew per title, with credited category | Define team membership |
| `name.basics` | Person ID, name, birth and death years, primary professions | Person-level records |
| Wikipedia API | `nconst` to nationality and gender | Gender and nationality |
| `title.ratings` | Average rating, number of votes | `[keep only if used]` (as noted in the source document) |
| `title.crew` | Directors and writers | `[keep only if used]` (as noted in the source document) |

### Person-level attributes

The person table contains 15,878,867 records. IMDb does not provide gender or nationality, so both were supplemented. Each record carries a source flag (`original` or `name_inference`).

| Attribute | Method | Coding | Coverage |
| --- | --- | --- | --- |
| Nationality | Pretrained name classifier (`jxins/nameBERT-nationalityclassification`) applied to the full name; top-1 label and probability kept | Country label plus confidence | 15,411,325 records had no value before inference |
| Gender | `gender-guesser` applied to the first name | `male` / `mostly_male` → male; `female` / `mostly_female` → female; `unknown` and `andy` → left missing | 574,875 original; 12,375,479 inferred; 2,928,513 still missing |

### Sample construction

1. **Select films.** Keep `titleType = movie` with non-missing `startYear` ≥ 1950.
2. **Link teams.** Join the selected films to `title.principals` by title ID.
3. **Deduplicate.** Keep one record per person-film pair, since one person can hold several credited roles on the same film.
4. **Define the team.** All principals credited on the film.
5. **Compute team measures in release-year order.** Films from the same year are scored before any of them updates the collaboration history, so same-year films do not affect each other.
6. **Define the analysis sample.** Films from 1950 onward build each team's collaboration history, but only films released in 2000 or later enter the analysis.
7. **Apply quality filters.** Keep films with at least 10 (25th percentile) credited principals and at least 100 votes. Very small teams cannot yield reliable pairwise collaboration or Blau diversity measures (a team of 3 has only 3 pairs), and ratings based on few votes are noisy and unrepresentative. (Robustness checks vary the vote threshold from 10 to 1,000.)

**Resulting sample: 85,179 films and team records.**

### Team measures

| Variable | Definition |
| --- | --- |
| `team_size` | Number of team members |
| `pairwise_prior_collab` | Average number of prior collaborations across all member pairs |
| `pct_prev_connected` | Share of member pairs that had collaborated at least once before |

Both collaboration measures are missing for films with fewer than two team members.

### Data overview after cleaning

| Column | Count | Mean | Std | Min | Max | Skew |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `pairwise_prior_collab` | 214,637 | 0.39 | 4.95 | 0.00 | 263.33 | 37.47 |
| `pct_prev_connected` | 214,637 | 0.09 | 0.15 | 0.00 | 1.00 | 3.26 |
| `team_size` | 217,093 | 13.49 | 5.47 | 1 | 40 | −0.34 |
| `startYear` | 217,093 | 2015.43 | 7.01 | 2000 | 2026 | −0.39 |
| `numVotes` | 217,093 | 4,359.36 | 40,528.59 | 5 | 3,258,027 | 24.63 |
| `gender_known_n` | 217,093 | 11.85 | 5.54 | 0 | 39 | −0.09 |
| `gender_blau` | 216,028 | 0.36 | 0.15 | 0.00 | 0.74 | −1.23 |
| `nationality_known_n` | 217,093 | 13.49 | 5.47 | 0 | 40 | −0.34 |
| `nationality_blau` | 217,092 | 0.46 | 0.25 | 0.00 | 0.93 | −0.45 |
| `popularity_mean` | 217,092 | 3.46 | 0.61 | 1.00 | 4.00 | −1.48 |
| `popularity_median` | 217,092 | 3.70 | 0.78 | 1.00 | 4.00 | −2.57 |
| `popularity_max` | 217,092 | 3.98 | 0.24 | 1.00 | 4.00 | −10.46 |
| `background_diversity_mean` | 217,092 | 2.19 | 0.46 | 1.00 | 3.00 | −0.15 |
| `background_diversity_median` | 217,092 | 2.28 | 0.80 | 1.00 | 3.00 | −0.56 |
| `averageRating` | 217,093 | 6.23 | 1.49 | 1.00 | 10.00 | −0.44 |

## Analytical Steps

1. **Explore the data.** Plot average rating by decile of each familiarity and diversity measure, raw and net of controls, to see the shape of each relationship.
2. **Prepare the variables.** Log-transform right-skewed variables and standardize all predictors using z-scores. This allows each coefficient to represent the change in rating associated with a one-standard-deviation increase in the predictor, making the effects of different variables directly comparable.
3. **Fit a base model (M0).** Regress average rating on controls only: popularity, log team size, log runtime, share of members with known gender, number of genres, genre dummies and year fixed effects.
4. **Add terms step by step.**
   - M1 adds familiarity
   - M2 adds the three diversity measures
   - M3 adds both
   - M4 adds the familiarity × diversity interactions
   - M5 adds the squared familiarity term

   Compare coefficients, R-squared and adjusted R-squared across models.
5. **Visualize the results.** Plot the marginal effect of each diversity measure at different levels of familiarity to interpret the interactions.
6. **Check robustness.** Re-estimate the key model with alternative vote thresholds, measures, weights, sample exclusions and subsamples.

## Results

### Regression results

Rating points per +1 SD:

| Variable | M0 | M1 | M2 | M3 | M4 | M5 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Familiarity (z) | | −0.021*** | | −0.025*** | −0.032*** | 0.043*** |
| **Familiarity² (z)** | | | | | | **−0.033*** |
| Gender diversity (z) | | | 0.007 | 0.005 | 0.004 | 0.004 |
| Nationality diversity (z) | | | −0.041*** | −0.044*** | −0.042*** | −0.038*** |
| Background diversity (z) | | | −0.086*** | −0.084*** | −0.085*** | −0.085*** |
| Fam × Gender | | | | | 0.017*** | 0.011* |
| Fam × Nationality | | | | | 0.000 | −0.013** |
| **Fam × Background** | | | | | **0.062*** | **0.064*** |
| R² | 0.3287 | 0.3289 | 0.3322 | 0.3325 | 0.3344 | 0.3358 |

### Key takeaways

- **Familiarity follows an inverted U.** The decile plot (using `pct_prev_connected` as the familiarity measure) shows an inverted U, so a squared term is added in model M5.
- **Nationality and background diversity are associated with lower ratings.** Model M3 shows that nationality diversity (−0.044) and background diversity (−0.084) are associated with lower ratings, while gender diversity shows no clear association.
- **Familiarity changes how background diversity relates to ratings.** Model M5 shows that at average familiarity (z = 0) the association is negative (−0.085), but it weakens by 0.064 for each additional standard deviation of familiarity, and turns slightly positive only above about +1.3 SD.
- **The gender diversity main effect is not significant (0.004).** This means that for teams with average familiarity, gender diversity has no clear effect on performance.

> The decile plot and the marginal-effect plots (gender, nationality and background diversity across familiarity levels) are in the original PDF, on pages 5 and 6.

## Discussion and Recommendations

### Discussion

1. **Familiarity helps performance, but only up to a point.** Teams perform better as members get to know each other, peaking at roughly 0.6 SD above average familiarity. Beyond that point, performance starts to decline.
2. **Diversity in professional background and nationality is linked to lower performance.** A team that is 1 SD more diverse in professional background is rated about 0.085 points lower, and about 0.04 points lower for nationality. Gender diversity shows no clear effect.
3. **Familiarity reduces the cost of professional-background diversity, but not nationality diversity.** As teams get to know each other, the penalty for background diversity shrinks and is roughly offset at about 1.3 SD above average familiarity. For nationality diversity, the penalty does not shrink with familiarity.

### Recommendations

1. **Build diverse teams and invest in team bonding.** Bring together members from diverse professional backgrounds, while providing opportunities for them to build familiarity and develop effective working relationships.
2. **Refresh established teams to prevent stagnation.** Long-standing teams may become less effective over time. Consider gradually introducing new members to bring fresh perspectives, while allowing sufficient time for them to integrate into the team.

## Conclusion

**Diversity does not automatically improve team performance; its benefits depend on type of diversity and team familiarity.**

In our film data, teams with more diverse professional backgrounds, and to a lesser extent nationalities, tend to receive lower ratings, while gender diversity shows no clear association with performance. However, familiarity can mitigate the negative association between professional background diversity and performance. This negative association disappears only among highly familiar teams, suggesting that established working relationships may help reduce coordination costs and enable teams to better leverage diverse perspectives.

## Limitations

- **Inferred attributes.** Name-based nationality and gender are inferences, not observed attributes, and carry classification error. Low-confidence nationality predictions are retained with their probability recorded.
- **Truncated history.** Collaborations before 1950 are not observed, and the observable history lengthens with release year, so later films have more history by construction.

## Next Steps

- **Examine the cumulative effect of diversity.** Combine different diversity dimensions into an overall diversity measure to assess their combined relationship with team performance.
- **Expand the range of performance measures.** Include additional business-related outcomes, such as production budget and box office revenue, to investigate whether these features relate to commercial success.
- **Identify the optimal combination of familiarity and diversity.** Explore how different levels of team familiarity and diversity interact to identify the conditions associated with the strongest team performance.

