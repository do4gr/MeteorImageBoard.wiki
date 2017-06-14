# Karma + Algorithm for Lists

## Karma
### Upvote: +5
### Downvote: -5
### Comment: +2 (doesn't matter if negative or positive)

Karma = (Upvotes.count - Downvotes.count) * 5 + Comments.count 

## List Algorithm

### Hot - Range: 7 Days, Order: Karma(Descending)
Hot is for overall best posts in a long range for our purpose (not too many posts a week) it is set to one week.
### Trending - Range: 1 Day, Order: Karma(Descending)
Trending is for overall best posts in a rather short range (here still 24h since we don't expect each solution to have millions of users).
### Fresh - Range: unbound, Order: Date(Descending)
Fresh simply for new posts. A range is not necessary. It is just ordered by it's release day (Descending).