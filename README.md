# Recmix
Cluster-based music recommendation system with a twist.

> Research project for the Algorithms and Programming Languages _(Machine Learning)_ subject at the French University in Armenia.

Most cluster-based recommendation systems suggest content from the same cluster as the user. While this increases the likelihood of a positive match by leveraging existing preferences, it often leads to repetitive suggestions and limits the user's exposure to new genres or artists.

Instead, Recmix encourages discovery: besides the user's nearest cluster, it also suggests music from the furthest cluster to the user.

## Project structure
The project is structured into 3 Jupyter notebooks:
- `Dataset_Collection.ipynb` - data pre-processing and enrichment through scraping,
- `Dataset_Cleaning.ipynb` - data cleaning and encoding,
- `Training.ipynb` - model training, evaluation and recommendation algorithm.

## Methodology
### Dataset
The dataset is based on a ListenBrainz data dump. ListenBrainz is a service where users track their listening history; it was chosen due to it providing complete data dumps. Due to resource constraints, an incremental dump containing approximately 1.1 million listening entries was picked, of which 60 thousand entries were randomly sampled.

This sample was then enriched with per-album genre tags scraped from Discogs using the Discogs API, which were encoded into dummy variables (similarly to one-hot encoding, but allowing for one album to have multiple genres). To reduce the amount of requests and to account for potential incorrect artist name and album title tagging by ListenBrainz users, normalized album titles are obtained from the Discogs API. Data irrelevant to this task was discarded.

Finally, the data is transformed from a list of listening entries to aggregate per-user history, showing the number of times a user has listened to each of the found genres.

The finished dataset has 15 features: the user's ID, `user_id`, and their listening history in the form of 14 genres as identified by Discogs:
- Blues,
- Brass & Military,
- Children's,
- Classical,
- Electronic,
- Folk _(renamed from Folk, Country, & World)_,
- Funk/Soul,
- Hip-Hop,
- Jazz,
- Latin,
- Non-Music,
- Pop,
- Reggae,
- Rock,
- Stage & Screen.

Due to issues in the dataset collection process (see [Limitations](#limitations)), the finished dataset contains 36144 samples from 4179 users.

### Modelling
A k-means clustering model was trained on the assembled dataset, with the number of clusters (30) picked using the elbow method. The model was evaluated by calculating a silhouette score; on our dataset, the model achieved a silhouette score of approximately 0.9062, indicating good clustering.

### Recommendation algorithm
Our proposed recommendation algorithm uses the clustering model to predict a cluster for the user given their listening history. Then, all clusters found by the model are ranked based on distance between centroids, of which the closest (excluding the user's own) are picked. Finally, the algorithm samples, at most, 10 albums listened to by users from each of those clusters, using the full listening history dataset. These albums are then presented as recommendations to the user.

## Limitations
Our current Discogs scraping approach has several limitations. Most notably, the process requires a considerable amount of time to finish due to Discogs' rate limit. Our approach for searching album genres is also flawed in that, occasionally, an album is resolved as another, sometimes unrelated album. Finally, 39.04% of the albums in our dataset were not found on Discogs.