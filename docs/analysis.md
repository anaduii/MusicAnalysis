---
layout: default
title: Analysis
permalink: /analysis.html
---

[&larr; Back to home](./)

# Popular for Its Genre: What Makes a Spotify Track Stand Out?

**By:** Anadi Ghimire

*A DSC 80 data science project at UCSD, using Spotify track and artist data.*

---

## Introduction

Every track on Spotify gets a **popularity score from 0 to 100**. That number decides which songs gets into playlists and recommendations, so it quietly dictates which music gets heard. This score is not relative per genre and instead based on the most popular songs at the moment, 
so a score of 40 means very different things in different corners of music: it would be a hit in Iranian pop and a flop in K-pop.

This project asks one question:

> **What separates a track that is popular *for its genre* from one that is not, and can audio features plus artist information predict it?**

This matters to listeners curious about why some songs break out, and to artists and labels deciding where to put effort: is it how a track *sounds*, or *who* made it?

**The data.** I combine two Spotify datasets:

* `music_tracks.csv`: **114,000 rows**, one per track and genre (89,741 unique tracks across 114 genres), with audio features, release date and a popularity score.
* `artists.csv`: **1,162,095 rows**, one per artist, with follower counts and an artist popularity score.

After cleaning and focusing on six genres, my analysis table has **5,881 rows** (5,784 unique tracks).

**Columns used in this project**

| Column | Description |
|---|---|
| `track_genre` | Genre the track was sampled from |
| `track_popularity` | Spotify popularity score of the track (0-100) |
| `explicit` | Whether the track has explicit lyrics |
| `release_year` | Year of release (from `release_date`) |
| `duration_ms` | Track length in milliseconds |
| `danceability`, `energy`, `valence` | 0-1 scores of how danceable, intense and positive a track sounds |
| `acousticness`, `speechiness`, `instrumentalness`, `liveness` | 0-1 scores for acoustic sound, spoken words, absence of vocals and live-audience sound |
| `loudness`, `tempo` | Overall loudness in dB; estimated tempo in beats per minute |
| `key`, `mode`, `time_signature` | Musical key, major/minor, beats per bar |
| `followers` | The artist's follower count |
| `artist_popularity` | Spotify popularity score of the artist (0-100) |

---

## Data Cleaning and Exploratory Data Analysis

### Cleaning

Each step follows from how the data was generated:

1. **Zeros that really mean "missing".** Spotify's audio analysis reports `tempo = 0` and `time_signature = 0` when it fails to detect a beat, so a tempo of 0 BPM is not a real measurement. I replaced these zeros with `NaN` (89 and 163 rows in the full file) so they cannot distort averages.
2. **Mixed-precision dates.** About a third of tracks (36%) record only a release *year*, others a year and month, others a full date. I extracted `release_year`, which every row has, rather than trying to build exact dates.
3. **Collaborations.** The `artists` field lists all credited artists separated by `;`. I counted them (`num_artists`) and split the field so each artist can be matched to the artists file. The first-listed artist is treated as the track's primary artist.
4. **Joining tracks to artists.** The tracks file has no artist ID, so I joined on the artist **name**. Names are not unique (27,665 duplicates), so I kept the artist with the most followers. I used a **left join** so tracks without a match are *kept*: 7.9% of tracks in my analysis table have no artist match, and dropping them would remove a non-random group (see Assessment of Missingness).
5. **Choosing genres.** I used six genres: the two most popular (pop-film, k-pop), the two least popular (iranian, romance), and two chosen to sound as different as possible from those four (comedy, which is mostly spoken word, and drum-and-bass). Distance was measured on standardized average audio features. Two genres being pop-like is a deliberate trade-off: they are the two most popular genres in the data.
6. **One row per track and genre.** The same song can appear under several genres, so I kept one row per (track, genre). This matters later: a song must never be in both the training and test sets.
7. **Defining "popular for its genre".** A track is **popular** if its popularity is above the 75th percentile of *its own genre*. A single cutoff would not work: iranian and romance tracks have a popularity of exactly 0 about 60-65% of the time, so a fixed cutoff would let the genre label alone give away the answer.

**Head of the cleaned data**

| track_name                        | track_genre   |   track_popularity | explicit   |   release_year |   energy |   tempo |   num_artists |   followers |   artist_popularity | is_popular   |
|:----------------------------------|:--------------|-------------------:|:-----------|---------------:|---------:|--------:|--------------:|------------:|--------------------:|:-------------|
| Everyday Normal Guy 2             | comedy        |                 75 | True       |           2009 |    0.731 |  90.302 |             1 |       98419 |                  50 | True         |
| Freaky Friday (feat. Chris Brown) | comedy        |                 45 | True       |           2018 |    0.599 | 133.123 |             2 |     1795428 |                  70 | True         |
| Earth                             | comedy        |                 40 | True       |           2019 |    0.664 |  95.941 |             1 |     1795428 |                  70 | True         |
| Because I Got High                | comedy        |                 69 | True       |           2001 |    0.341 | 166.01  |             1 |      301187 |                  65 | True         |
| I Just Had Sex                    | comedy        |                 63 | True       |           2011 |    0.811 | 167.995 |             2 |      967665 |                  65 | True         |

### Univariate analysis

<iframe
  src="assets/uni_track_popularity.html"
  width="100%"
  height="520"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

Track popularity looks completely different from genre to genre. pop-film and k-pop cluster around 60, comedy and drum-and-bass sit in the 20s, and iranian and romance are piled up at 0 (about 66% and 61% of their tracks have a popularity of exactly 0). This is why "popular" has to be defined relative to the genre.

<iframe
  src="assets/uni_tempo.html"
  width="100%"
  height="520"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

Tempo has a median of 118 BPM. The second bump near 170 BPM comes largely from drum-and-bass, whose tracks average about 156 BPM.

### Bivariate analysis

<iframe
  src="assets/bi_popularity_by_genre.html"
  width="100%"
  height="520"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

The boxes confirm the gap between genres (medians of 60 for pop-film and k-pop, 23 for comedy, 19 for drum-and-bass, and 0 for iranian and romance). k-pop is much more spread out (middle half 48-69) than pop-film (57-64), so a given score is a bigger deal in one than the other.

<iframe
  src="assets/bi_artist_vs_track_popularity.html"
  width="100%"
  height="520"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

Tracks by popular artists tend to be popular themselves (correlation 0.83 overall). A lot of that is just genre: *within* a genre the correlation ranges from 0.02 for pop-film to 0.68 for iranian, so artist popularity matters most where track popularity varies the most.

### Interesting aggregates

| track_genre   | n_tracks   | mean_track_pop   | median_track_pop   | mean_artist_pop   | median_followers   | pct_explicit   | pct_tempo_missing   |
|:--------------|:-----------|:-----------------|:-------------------|:------------------|:-------------------|:---------------|:--------------------|
| pop-film      | 999        | 59.28            | 60.00              | 67.91             | 2,085,631          | 0.00           | 0.21                |
| k-pop         | 998        | 56.96            | 60.00              | 72.57             | 2,325,222          | 0.05           | 0.18                |
| drum-and-bass | 996        | 26.63            | 19.00              | 50.73             | 50,014             | 0.03           | 0.10                |
| comedy        | 996        | 24.64            | 23.00              | 37.78             | 17,040             | 0.66           | 0.15                |
| romance       | 904        | 3.55             | 0.00               | 17.80             | 857                | 0.00           | 0.38                |
| iranian       | 988        | 2.22             | 0.00               | 11.70             | 451                | 0.08           | 0.24                |

Genre popularity tracks artist reach. pop-film and k-pop tracks come from artists with a median of about 2 million followers, versus 451 for iranian and 857 for romance. Comedy is by far the most explicit genre (66% of tracks). Romance and iranian also have the most missing tempo values (38% and 24%), which comes up next.

| track_genre   | share popular (not explicit)   | share popular (explicit)   | n tracks (not explicit)   | n tracks (explicit)   |
|:--------------|:-------------------------------|:---------------------------|:--------------------------|:----------------------|
| comedy        | 0.16                           | 0.21                       | 343                       | 653                   |
| drum-and-bass | 0.24                           | 0.46                       | 970                       | 26                    |
| iranian       | 0.25                           | 0.18                       | 910                       | 78                    |
| k-pop         | 0.22                           | 0.24                       | 949                       | 49                    |
| pop-film      | 0.21                           | 1.00                       | 998                       | 1                     |
| romance       | 0.22                           | 0.00                       | 900                       | 4                     |

This pivot table shows the share of tracks that are popular *within* their genre, split by the explicit flag. Among non-explicit tracks the share is 16-25% in every genre, as expected from a target defined within genre. The clearest gap with a decent sample is comedy (21% for explicit vs. 16% for non-explicit, with 653 and 343 tracks). The 46% for explicit drum-and-bass rests on only 26 tracks, and pop-film and romance have almost no explicit tracks, so those cells should not be over-interpreted.

---

## Assessment of Missingness

### Is any column NMAR?

I believe **`tempo`** is **NMAR** (not missing at random). Spotify estimates tempo from the audio, and for tracks without a steady, detectable beat (ambient pieces, spoken word, free-form recordings) the estimate fails. So whether tempo is recorded depends on the tempo or rhythm itself, which is exactly the value that is missing. Data that would help: a beat-detection confidence score or a "rhythmic strength" measure for each track. With it, the missingness could be explained by an observed column, which would make it MAR instead.

### Does missingness depend on other columns?

I tested two columns with missingness using permutation tests (2,000 shuffles each, significance level 0.05). I used the absolute difference in means for numeric columns and the total variation distance (TVD) for categorical ones.

| missing column    | tested against   | statistic   |   observed | p-value   | depends (p < 0.05)   |
|:------------------|:-----------------|:------------|-----------:|:----------|:---------------------|
| tempo             | track_genre      | tvd         |     0.1936 | < 0.0005  | True                 |
| tempo             | acousticness     | mean        |     0.1655 | < 0.0005  | True                 |
| tempo             | duration_ms      | mean        |  4707.92   | 0.2790    | False                |
| tempo             | mode             | tvd         |     0.0213 | 0.1970    | False                |
| artist_popularity | track_genre      | tvd         |     0.6469 | < 0.0005  | True                 |
| artist_popularity | track_popularity | mean        |    27.1571 | < 0.0005  | True                 |
| artist_popularity | duration_ms      | mean        | 10532.3    | 0.1225    | False                |
| artist_popularity | explicit         | tvd         |     0.0463 | 0.0055    | True                 |

* **`tempo` (20.8% missing) is MAR.** Its missingness depends on `track_genre` (from 10% missing in drum-and-bass to 38% in romance) and on `acousticness`: tracks with missing tempo are more acoustic (mean 0.59 vs. 0.42). It does *not* depend on `duration_ms` or `mode`, so for those columns we fail to reject that the missingness is unrelated to them.
* **The artist columns (7.9% missing together) are MAR.** They go missing when a track's artist name has no match in the artists file. That depends on genre (iranian and romance tracks are far more likely to go unmatched, possibly because of transliterated or non-Latin names), on `track_popularity` (unmatched tracks average about 4 vs. 32 for matched ones) and on `explicit`, but not on `duration_ms`.

<iframe
  src="assets/miss_acousticness_box.html"
  width="100%"
  height="520"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

When tempo is missing, the tracks are noticeably more acoustic: the median acousticness is 0.70, compared with 0.35 when tempo is present. That shift is what the first significant test picks up.

<iframe
  src="assets/miss_perm_acousticness.html"
  width="100%"
  height="520"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

Under the null hypothesis that tempo is missing at random with respect to acousticness, shuffling the labels almost always gives differences below 0.03 (the largest of 2,000 shuffles was about 0.05). The observed difference (red line) is about 0.17, far outside that range, so the data are inconsistent with the missingness being unrelated to acousticness.

---

## Hypothesis Testing

**Question:** among tracks in the same genre, do popular tracks sound happier than less popular ones?

* **Null hypothesis:** the mean `valence` of popular tracks (top 25% of their genre) equals that of the other tracks; any difference is due to chance.
* **Alternative hypothesis:** the mean `valence` of popular tracks is different from that of non-popular tracks (two-sided).
* **Test statistic:** mean valence of popular tracks minus mean valence of non-popular tracks.
* **Significance level:** 0.05.
* **Method:** a permutation test with 10,000 shuffles of the popular / not-popular labels.

I chose a permutation test because it needs no assumptions about the shape of the valence distribution. Because "popular" is defined within each genre, about the same share of tracks is popular in every genre, so shuffling the labels is a fair way to simulate the null. The difference in means is a natural statistic for "do they sound different on average", and a two-sided alternative is appropriate because I had no strong prior about the direction.

<iframe
  src="assets/hypothesis_valence.html"
  width="100%"
  height="520"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

**Result:** the observed difference is **-0.019** and the p-value is **0.017**. Since 0.017 is below 0.05, I **reject the null hypothesis**: the data are inconsistent with popular and non-popular tracks having the same mean valence within a genre, and the popular ones are slightly *less* happy-sounding on average. This is a small effect (about 0.02 on a 0-1 scale), and because this is observational data the test shows an association, not that valence causes popularity.

---

## Framing a Prediction Problem

**Problem:** predict whether a track will be popular *for its genre*. This is a **binary classification** problem.

**Response variable:** `is_popular`, which is true when a track's popularity is above the 75th percentile of its own genre. I chose a within-genre target (rather than "popularity above 50", say) so the model cannot succeed just by recognizing the genre: some of my genres are almost never above a fixed cutoff and others almost always are. About 22% of tracks are popular (19-25% in every genre). One limitation: in iranian and romance about 60-65% of tracks have a popularity of 0, so "popular" there only means "above 3" or "above 6", a weaker notion of popularity than in pop-film or k-pop.

**Metric:** **F1 score on the popular class.** Only about 22% of tracks are popular, so accuracy is misleading: a model that always says "not popular" is about 78% accurate while finding no popular tracks at all. F1 balances precision (when we say popular, are we right?) and recall (how many popular tracks do we catch?), and both kinds of mistake matter here. I also report precision, recall and ROC-AUC.

**Time of prediction:** the model is meant to be used when a track is released or about to be. It uses only information available then:

* the audio features, duration, `explicit`, genre, key, mode and time signature, all of which are fixed once the recording exists;
* the release year, the number of artists and whether the track shares its album's title, all known at release;
* the artist's `followers`, `artist_popularity` and number of genre tags, which exist for an artist before their new track comes out.

It does **not** use `track_popularity` or anything derived from it. One honest caveat: Spotify computes artist popularity partly from an artist's recent tracks, so it can contain some information about the very track being predicted. I measure how much the model relies on it in the Final Model section.

---

## Baseline Model

**Model:** logistic regression (with balanced class weights), implemented in a single scikit-learn `Pipeline`.

**Features (9 in total):**

* **7 quantitative:** `danceability`, `energy`, `loudness`, `acousticness`, `valence`, `tempo`, `duration_ms`. Missing values are filled with the median and the columns are standardized.
* **0 ordinal.**
* **2 nominal:** `track_genre` and `explicit`, one-hot encoded.

**Evaluation:** a single 80/20 train/test split, **grouped by track ID** so a song that appears under two genres can never be in both sets. All numbers are on the held-out test set.

| model                        |   accuracy |   precision |   recall |    F1 |   ROC-AUC |
|:-----------------------------|-----------:|------------:|---------:|------:|----------:|
| Dummy (always not popular)   |      0.787 |       0     |    0     | 0     |     0.5   |
| Baseline logistic regression |      0.542 |       0.252 |    0.582 | 0.351 |     0.591 |

**Is it good?** No. Its F1 is only 0.351 and its ROC-AUC is 0.591, barely above the 0.5 of random guessing. Precision is just 0.252, so three out of four tracks it calls popular are not. The "always not popular" dummy has the best accuracy (0.787) but an F1 of 0, which is why accuracy is not the metric. Audio features and genre, combined linearly, say little about popularity *within* a genre.

---

## Final Model

**Algorithm:** a **random forest classifier**, chosen because it can pick up interactions (for example, the same energy level meaning different things in comedy and drum-and-bass) without me specifying them. Everything runs in one `Pipeline`.

**Features added, and why:**

* **`energy_to_acoustic`** (energy divided by acousticness). Energy and acousticness are strongly negatively related (correlation -0.65 here) because loud, produced tracks and quiet, acoustic ones sit at opposite ends of how music is made. The ratio puts that contrast into one number.
* **`dance_x_valence`** (danceability times valence). Tracks that are both danceable and upbeat suit party and workout playlists, which are major sources of streams. The product is high only when *both* are high.
* **`is_collab`** (more than one credited artist). Collaborations combine fan bases, so they have more ways to reach listeners.
* **From the cleaning and join steps:** `release_year`, `num_artists`, `title_matches_album` (a title that equals the album name is typical of a single release), and the artist's `followers`, `artist_popularity` and number of genre tags, since *who* made a track is part of how it reaches listeners.

I deliberately did not use scalers or log transforms for this model: trees split on the *order* of values, so monotone transformations would leave its predictions unchanged.

**Hyperparameters:** I tuned `max_depth` (how closely the forest can memorize individual tracks), `min_samples_leaf` (smooths leaves so they don't fit a handful of tracks), `max_features` (how many features each split sees, which controls how correlated the trees are) and `class_weight` (reweights the minority "popular" class, which matters because the metric is F1). I used `GridSearchCV` with 3-fold `GroupKFold` cross-validation, scored by F1, on the training set only. The grouped folds keep a song's rows together, so the search cannot reward memorization. The best setting was **`max_depth=None`, `min_samples_leaf=3`, `max_features='sqrt'`, `class_weight='balanced'`, 200 trees** (cross-validated F1 of 0.599), and it was refit on the whole training set before touching the test set.

**Results on the same test set as the baseline** (rows 2-4 are an ablation to show where the gain comes from):

| model                                              |   accuracy |   precision |   recall |    F1 |   ROC-AUC |
|:---------------------------------------------------|-----------:|------------:|---------:|------:|----------:|
| Baseline logistic regression                       |      0.542 |       0.252 |    0.582 | 0.351 |     0.591 |
| RF, baseline features                              |      0.779 |       0.483 |    0.502 | 0.492 |     0.761 |
| RF + track features + artist stats (no engineered) |      0.847 |       0.635 |    0.665 | 0.65  |     0.871 |
| RF + engineered, NO artist stats                   |      0.782 |       0.489 |    0.462 | 0.475 |     0.771 |
| FINAL: tuned RF, all features                      |      0.846 |       0.634 |    0.661 | 0.647 |     0.866 |

The final model clearly improves on the baseline: **F1 rises from 0.351 to 0.647** and ROC-AUC from 0.591 to 0.866, with both precision (0.252 to 0.634) and recall (0.582 to 0.661) improving. Looking at the ablation:

* Switching from logistic regression to a random forest on the *same* features raises F1 from 0.351 to 0.492, so the relationship between sound and popularity is non-linear and differs by genre.
* Adding artist statistics raises F1 to about 0.65. **Most of the improvement comes from knowing who the artist is.** Without artist statistics, F1 is only about 0.48.
* The three engineered features did **not** measurably change test F1 (about 0.650 without them vs. 0.647 with them). I kept them because each captures a plausible mechanism, but I cannot claim they improved the model.

<iframe
  src="assets/final_confusion_matrix.html"
  width="100%"
  height="450"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

The confusion matrix shows the model's trade-off on the test set: of the 251 popular tracks in the test set it finds 166 (66%) and misses 85, and of the 262 tracks it flags as popular, 96 (37%) are not.

---

## Fairness Analysis

**Question:** does the final model perform worse for tracks by *emerging* artists than for tracks by *established* artists?

* **Group X (emerging):** tracks whose artist has fewer followers than the median in the training set.
* **Group Y (established):** tracks whose artist has at least that many followers. Tracks with no matched artist are excluded.
* **Evaluation metric:** **precision**. When the model says a track will be popular, how often is it right? A model that over-promises to emerging artists would send them misleading signals.
* **Null hypothesis:** the model is fair: its precision for emerging and established artists is roughly the same, and any difference is due to chance.
* **Alternative hypothesis:** the model is unfair: its precision is *lower* for emerging artists than for established artists.
* **Test statistic:** precision (emerging) minus precision (established).
* **Significance level:** 0.05, with 5,000 permutations of the group labels and using only the final fitted model.

| group       |   n |   share actually popular |   share predicted popular |   precision |   recall |
|:------------|----:|-------------------------:|--------------------------:|------------:|---------:|
| emerging    | 542 |                    0.196 |                     0.179 |       0.732 |    0.67  |
| established | 540 |                    0.246 |                     0.302 |       0.571 |    0.699 |

<iframe
  src="assets/fairness_permutation.html"
  width="100%"
  height="450"
  frameborder="0"
  style="max-width: 800px;"
></iframe>

**Result:** precision is **0.732** for emerging artists and **0.571** for established artists, a difference of +0.161. The one-sided p-value is **0.996**, so I **fail to reject the null hypothesis**: there is no evidence that the model is *less* precise for emerging artists. The difference actually goes the other way. Another exploratory two-sided test gave a p = 0.007, suggesting the groups do differ, but in the reverse direction. The table shows why: the model predicts "popular" for 30% of established-artist tracks but only 18% of emerging-artist tracks, while 25% and 20% are actually popular, so it over-promises tracks from established artists. Each group has only about 540 test tracks, so I treat this as something to watch, not a settled finding.
