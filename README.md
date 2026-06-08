# Moosic - Automated Playlist Creation with K-Means Clustering

An exploration of whether Spotify's numerical audio features alone are enough to
group around 5,000 songs into coherent playlists, without genres, tags, or any
listening history to lean on.

## Background

Moosic is a startup that curates its playlists entirely by hand. The approach works,
but it does not scale, and the curation team cannot keep pace with demand. The
question this project set out to answer is a practical one: can a clustering model
group songs into playlists that genuinely belong together, using only the audio
features Spotify provides, such as danceability, energy, valence, and tempo? A
positive result would give the curators a substantial head start. A negative result
is equally valuable, because it tells the business where the limits of this data lie
before any further investment is made.

## Approach

I began by cleaning and exploring the dataset of 5,235 songs, which came down to
5,112 after removing duplicates, and examined how each audio feature was distributed
and how the features related to one another. From the original nine features I
selected four - danceability, energy, valence, and tempo - removing those that were
heavily skewed or largely redundant. This decision proved to be the most influential
one in the entire project.

With the feature set settled, I tested DBSCAN to check for natural dense regions or
outliers, and then applied K-Means for the clustering itself, selecting the number
of clusters using elbow and silhouette analysis. I evaluated the results in two
ways: statistically, through the silhouette score, and qualitatively, by listening
through sample clusters to judge whether they held together as playlists.

## Results

DBSCAN did not produce anything useful on this data. The songs are distributed too
evenly across the four features for a density-based method to find structure, and
every configuration either grouped everything into a single cluster or split the data
arbitrarily with poor scores.

K-Means at k=46 produced musically coherent playlists, cleanly separating calm jazz
and classical pieces from high-energy dance tracks and upbeat, feel-good songs. The
silhouette score settled at 0.21, with only around 4.8% of songs falling on the wrong
side of a cluster boundary. The score is moderate rather than strong, but it is
consistent.

The clearest finding was that audio features capture energy rather than genre. Two
songs can share almost identical numerical profiles and still feel entirely different,
which is why jazz and classical ended up together and reggaeton sat alongside rock.
The model groups songs by how they feel, not by the labels a listener would assign.

## Limitations

Because clustering is driven by sonic profile, a degree of genre-mixing is unavoidable
with this dataset. K-Means also offers no control over cluster size: the resulting
playlists ranged from 41 to 235 songs, so reaching an editorial target of roughly 50
would require an additional splitting and merging step beyond the scope of this
prototype. The silhouette score of 0.21 reflects soft rather than sharp boundaries,
which is consistent with data that varies gradually rather than forming distinct
groups. Finally, dimensions such as lyrics, genre labels, and real listening behaviour
would all add signal that raw audio features cannot provide.

## Tech

Python, pandas, numpy, scikit-learn (K-Means, DBSCAN, MinMaxScaler, silhouette
analysis), matplotlib, seaborn, and Jupyter.

## Running the project

```bash
pip install -r requirements.txt          # or: pandas numpy scikit-learn matplotlib seaborn
jupyter notebook moosic_playlist_clustering.ipynb
```

The dataset is included in the `data/` folder. Running the notebook from top to bottom
reproduces the full workflow, from cleaning and exploration through to the final
playlists.

## Contact

Alex Barnby · [github.com/AlexBarnby](https://github.com/AlexBarnby)
