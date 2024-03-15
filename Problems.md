# Problems and concerns

## Movie filtering
The idea was to allow user use any combination of inputs, but it was hard to bring to life. I ended up making 16 request only for filtering because I was not able to figure out I way to do it all only with one @GetMapping.
The possible solution would be return type of Optional from frontend to check if it is empty or not and filter it next steps but I did not find a way to do it so I had to make it all separated.

## Recommendation rate based on bookings
I calculate recommendation based on certain user and save it as value of movie which is a bad solution for real movie theatre, because multiple users could not have their recommendation rates at the same time. 
The idea to overcome this is to create additional table Recommendations which primary key would be usernames of the users and it will have movie ratings based on user. When user is logged in the search would be more unique because it would be based on user preferences, not taken from the collective list of movies. Unfortunately I did not have time to bring this to life, but this is the way how I would resolve this problem.

## Updating entities
I feel like their is easier and more logical way to save recommendations and ratings

## My feelings
I enjoyed doing this project, new ideas were coming to my head all the time and I tried to bring to life the most of them.

## Requests
I am not sure whether to use @RequestParam or @PathVariable so I left it how it is to avoid big changes in code because I noticed it too late.

## API
The code is not ideal and I know it, but it works and I did not have enough time to make it right.
 