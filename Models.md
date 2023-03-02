# Description

We have to create three models. Which we'll be the primary model?
Maybe the auction listing: 
* **Auctions**: this model should have a pk for every item, a title, description, watchlist, bid put to this item, who is the owner of that auction (the id of the user), if the auction is active or not (maybe with a boolean value);
* **Bids**: the auction_id related to the table Auction, a field for the bids and a field to connect those bid to the user who made that;
* **Comments**: auction_id related to the table Auction, a field for the comments and a field to connect those comments to the user who made that;
* **Watchlist???**: maybe a table to represent who put an item in his watchlist
***

We also have to ensure that Django create for us the models **User** or we have to create by ourselves. 

*** 

Let's try to create a simple model for auction to see what happen...

***

So, users tables already exists and we don't need to create that. 
We have to create a auction table. 
### Auction
* pk is add by default by django;
* title, charfield
* description, charfield (or text field)
* owner, integer, who create the auction (related to user table)
* active, boolean, the auction is active or not
* (pub_date), datetime, the date the auction was created

***

### Bid
* auction_id, related to Auction
* amount, integer
* user_id, related to User

***

### Comment
* auction_id, integer, related to Auction
* comment, text
* user_id, related to User