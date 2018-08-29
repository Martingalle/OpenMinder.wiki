Soit le CSS suivant : 

```
.upvoted {
  font-weight: bold;
  color: green;
}

.downvoted {
  font-weight: bold;
  color: red;
}

.unvoted {
  font-weight: bold;
  color: gray;
}
```

L'adaptation de la classe pour un vote est : 

```
<ul>
  <% @opinion.tracks[0..3].each do |track| %>
    <li>
      <p>
        <strong><%= track.name %></strong>

        <!-- VOTE FROM CURRENT_USER ? -->
        <% if track.votes.select { |vote| vote.user == current_user && vote.status == 'up' }.any? %>
          <% up_class = "upvoted" %>
          <% down_class = "unvoted" %>
        <% elsif track.votes.select { |vote| vote.user == current_user && vote.status == 'down' }.any? %>
          <% up_class = "unvoted" %>
          <% down_class = "downvoted" %>
        <% else %>
          <% up_class = "unvoted" %>
          <% down_class = "unvoted" %>
        <% end %>

        <!-- UP -->
        <small>[
        <%= link_to 'up', opinion_upvote_path(@opinion, params: {track: track}), method: :post, class: up_class %>
        ]</small>

        <!-- DOWN -->
        <small>[
        <%= link_to 'down', opinion_downvote_path(@opinion, params: {track: track}), method: :post, class: down_class %>
        ]</small>

    </li>
  <% end %>
</ul>
```
