# Models methods

### User
* **user.opinions_added** => array of opinions: opinions added on the website by this user
* **user.tracks_added** => array of tracks: tracks added on the website by this user
* **user.genres** => array of genres: favorite genres of this user (got via tracks added)
* **user.votes** => array of votes: votes down by this user
* **user.tracks_voted** => array of tracks: tracks on which this user has voted
* **user.opinions_viewed** => array of opinions: opinions on which this user has voted (on a track related to this opinion)

### Opinion
* **opinion.creator** => single user: user that has created this opinion
* **opinion.tracks** => array of tracks: tracks that respond to this opinion
* **opinion.genres** => array of genres: genres of previous tracks (do not us!)
* **opinion.genres_occurrences** => array of hashes: each hash has a key [:genre] which is a genre instance and a key [:count] which is the number of times the genre appears in this opinion (through tracks)
* **opinion.genres_occurrences_desc** => previous hash ordered by number of times the genre appear in this opinion (descendant)
* **opinion.main_genre** => main genre appearing in this opinion
* **opinion.secondary_genre** => secondary main genre appearing in this opinion
* **opinion.related_opinions** => array of opinions: opinions sharing the same main genre than this opinion

### Track
* **track.creator** => single user: user that has created this track
* **track.genre** => single genre: genre of this track
* **track.opinion** => single opinion: opinion on which this track respond
* **track.users_voting** => array of user: users that had voted to this track
* **track.upvotes** => integer: count of upvotes on this track
* **track.downvotes** => integer: count of downvotes on this track
* **track.score** => difference between upvotes and downvotes on this track

### Vote
* **vote.user** => single user: user that has voted
* **vote.track** => single track: track on which the user has vote

### Genre
* **genre.main_related_opinions** => array of opinions: opinions in which main genre is this genre
* **genre.secondary_related_opinions** => array of opinions: opinions in which secondary main genre is this genre