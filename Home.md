# Models methods

### User
* **user.opinions_added** => array of opinions: opinions added on the website by the user
* **user.tracks_added** => array of tracks: tracks added on the website by the user
* **user.genres** => array of genres: favorite genres of the user (got via tracks added)
* **user.votes** => array of votes: votes down by the user
* **user.tracks_voted** => array of tracks: tracks on which user has voted
* **user.opinions_viewed** => array of opinions: opinions on which user has voted (on a track related to this opinion)

### Opinion
* **opinion.creator** => single user: user that has created the opinion
* **opinion.tracks** => array of tracks: tracks that respond to this opinion
* **opinion.genres** => array of genres: genres of previous tracks
* **opinion.genres_occurrences** => hash: keys are ids of genres and values are number of times the genre appears in the opinion (the hash is ordered by genres ids)
* **opinion.genres_occurrences_desc** => previous hash ordered by number of times the genre appear in the opinion (descendant)
* **opinion.main_genre** => main genre appearing in the opinion
* **opinion.secondary_genre** => secondary main genre appearing in the opinion

### Track
* **track.creator** => single user: user that has created the opinion
* **track.genre** => single genre: genre of the track
* **track.opinion** => single opinion: opinion on which the track respond
* **track.users_voting** => users that had voted to the track
* **track.upvotes** => count of upvotes
* **track.downvotes** => count of downvotes
* **track.score** => difference between upvotes and downvotes

### Vote
* **vote.user** => single user: user that has voted
* **vote.track** => single track: track on which the user has vote