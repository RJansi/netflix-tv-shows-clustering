# Netflix TV Shows Clustering – Streaming Catalogue Analysis

## Project Overview

This project uses unsupervised machine learning to group Netflix TV shows based on their characteristics. The objective is to identify patterns in the streaming catalogue and create meaningful groups that can help improve content organisation and discovery.

The project applies **K-Means clustering** and **Hierarchical Clustering** to explore similarities between TV shows and examines how removing country information affects the clustering results.

## Objectives

- Extract and analyse TV Shows from the Netflix catalogue.
- Prepare numerical features suitable for clustering.
- Apply feature scaling using StandardScaler.
- Determine a suitable number of clusters using the Elbow Method.
- Perform K-Means clustering.
- Perform Hierarchical Clustering using Ward's method.
- Compare the results of both clustering techniques.
- Evaluate the impact of removing the country feature.

## Dataset

**File:** `netflix_titles.csv`

The dataset contains Netflix titles, including movies and TV shows, with information such as title, director, cast, country, release year, rating, duration and genres.

For this project, only TV Shows were selected.

| Description | Count |
|---|---:|
| Total records in dataset | 7,787 |
| TV Shows selected | 2,410 |
| TV Shows retained after preprocessing | 2,408 |

Two records with missing maturity ratings were removed.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy

## Data Preprocessing and Feature Engineering

Five numerical features were created for clustering:

| Feature | Description |
|---|---|
| `seasons` | Number of seasons extracted from the duration column |
| `release_year` | Original release year of the TV show |
| `maturity` | Numerical maturity level derived from content ratings |
| `n_genres` | Number of genres associated with the show |
| `n_countries` | Number of countries associated with the show |

Content ratings were mapped to numerical maturity levels from 0 to 3. Records without ratings were removed, and the index was reset.

Missing country information was treated as one country for feature calculation.

StandardScaler was used to standardise the numerical features before clustering.

## Task 1 – Initial Analysis and Scaling

An initial K-Means model with four clusters was applied to the unscaled features.

The resulting group sizes were:

| Group | Number of Shows |
|---|---:|
| 0 | 1,785 |
| 1 | 518 |
| 2 | 95 |
| 3 | 10 |

After standardisation, the feature means were approximately zero and standard deviations approximately one.

## Task 2 – K-Means Clustering

The Elbow Method was used to evaluate different cluster counts from 1 to 8.

Based on the inertia values and the elbow plot, four clusters were selected.

**K-Means configuration:**
- Number of clusters: 4
- `n_init`: 10
- `random_state`: 42

### Final Group Sizes

| Group | Number of Shows |
|---|---:|
| 0 | 1,586 |
| 1 | 596 |
| 2 | 160 |
| 3 | 66 |
| **Total** | **2,408** |

### Group Interpretation

| Group | Suggested Description |
|---|---|
| 0 | Recent, mature-audience shows |
| 1 | Family and children's shows |
| 2 | Long-running series |
| 3 | International, family-oriented shows |

The group descriptions were based on average feature values and the percentage of titles tagged as Kids' TV.

## Task 3 – Hierarchical Clustering

Hierarchical clustering was performed using Ward's linkage method.

A random sample of 40 TV shows was selected using `random_state=42` to construct a dendrogram.

The final join height was approximately **9.38**.

The hierarchical clustering model was then applied to all 2,408 TV shows using four clusters.

### Hierarchical Group Sizes

| Group | Number of Shows |
|---|---:|
| 0 | 1,167 |
| 1 | 1,009 |
| 2 | 167 |
| 3 | 65 |
| **Total** | **2,408** |

### Comparison of Clustering Methods

The cross-tabulation showed that K-Means and Hierarchical Clustering produced different group assignments, although some groups showed strong overlap.

For example, 1,119 shows from K-Means Group 0 were assigned to Hierarchical Group 0, while 65 of the 66 shows in K-Means Group 3 were assigned to Hierarchical Group 3.

This demonstrates that different clustering algorithms can identify different group structures within the same dataset.

## Task 4 – Impact of Removing the Country Feature

To evaluate the importance of country information, K-Means clustering was repeated using only four features:

- `seasons`
- `release_year`
- `maturity`
- `n_genres`

The `n_countries` feature was removed, and the remaining features were standardised again.

### Comparison of Group Sizes

| Group | With Country Feature | Without Country Feature |
|---|---:|---:|
| 0 | 1,586 | 1,594 |
| 1 | 596 | 593 |
| 2 | 160 | 162 |
| 3 | 66 | 59 |

The group sizes changed after removing the country feature, indicating that country information influences the clustering structure.

## Key Findings

1. The Netflix TV catalogue contains different patterns based on seasons, release years, maturity ratings, genres and country information.
2. Four clusters provided a useful grouping structure for this analysis.
3. Group 2 contained long-running series, with an average of approximately 6.3 seasons.
4. Groups 1 and 3 had higher percentages of Kids' TV titles.
5. K-Means and Hierarchical Clustering produced different group assignments.
6. Removing the country feature changed the cluster sizes, showing that this feature contributes to the grouping process.

## Limitations

- Clustering is based on numerical features and does not directly consider storylines, viewer preferences, popularity or content quality.
- The selected number of clusters influences the grouping results.
- Different clustering algorithms may produce different group assignments.
- Group labels are descriptive interpretations rather than official Netflix categories.

## Final Recommendation

The streaming platform can use the four K-Means groups to organise its TV catalogue and improve content discovery. Group 2, with an average of 6.3 seasons, can help identify long-running series for viewers who prefer extended content. However, clustering has limitations: groups are based on numerical features and may not capture story themes, viewer preferences or content quality. Removing `n_countries` changes the group sizes from 1,586, 596, 160 and 66 to 1,594, 593, 162 and 59, showing that country information influences cluster assignments.

## Project Deliverable

The completed Google Colab notebook contains:

- Data preprocessing and feature engineering
- Initial K-Means clustering
- Elbow Method analysis
- K-Means group profiling
- Hierarchical clustering and dendrogram
- Comparison of clustering algorithms
- Feature removal experiment
- Final results dictionaries and written interpretations

## Conclusion

This project demonstrates how unsupervised machine learning can be used to discover patterns in a streaming catalogue. K-Means and Hierarchical Clustering provided different perspectives on grouping Netflix TV shows, while the feature removal experiment highlighted the influence of country information on the resulting clusters.