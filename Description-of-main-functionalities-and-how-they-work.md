# Description of main functionalities and how they work

Application allows to filter movies by genres, age limit, start time and language. Movies are filtered by recommendation percentage based on users watch history and rating, that is received from API request by movie name.
Best seats are recommended to user automatically, best seat is considered to be in the centre horizontally and vertically and in case of multiple seats, be next to each other.

Application has docker container that must be put to work before starting the application itself (detailed instructions in Readme).
It already has all the information so application can be used right away.

You are welcome to register user and have whole experience of choosing what to watch and booking tickets

# Movie
Every movie has movie id which is unique, name, genre(s), age limit, language, start time, run time, price 7 by default, description, image, recommendation that is calculated based on user watch history and rating that comes from api request.
## Filtered search
It is possible to filter movies by genres, age limit, language and start time.
Application can work with any combination (only genres, only age limit, age limit and language, all of mentioned etc).
Movies are always sorted by IMDb rating that is received from API request and user watch history (if user is logged in).

- **language:** get all movies in this language
- **start time:** get all movies start start at this time or past it
- **age-limit:** get movies with certain age limit and age limit smaller than given (idea behind it is that person who is 15 can already watch 12 rated movies and so on).
- **genre** get movies with given genre(s)



# Seats
Every seat has seat id which is unique, movie id where it belongs, seat number, client who has booked it in case it is booked and boolean value is booked. Seats are generated automatically and the amount of booked seats is random in range of 10% and 60 %.

## Seats recommendation
To get recommended seats, code takes in requested tickets amount and creates combinations of all seats regardless booked or not, finds the middle one that means that it is in the centre of the room, sums the numbers of the seats in this combination to get the middle value that will be ideal when searching for the available seats combination.

Creates combinations of only available seats. Sums up all the seat numbers in every combination and checks if it is consecutive or not. If it is, adds to map of consecutive combinations, if not consecutive, adds to map of not consecutive ones.

If there is consecutive combinations, chooses the one that has the closest sum to the middle value, if there is no consecutive ones, chooses from other map.

The best seat combination gets to be the one that is closest to middle value.


Regardless the input combination of filter criteria code iterates through movies using certain functions and gets the ones that meet expectations.

# Security
Every user has username, name and password.
Uses password encryption so user information will be secures. 
Checks username and password compatibility with existing users.

# Booking 
When user books seats in certain movie, the booking information is stored. 
Every booking has booking id which is unique, client who booked the seat, movie id that represents the movie, seats ids that represent the seats that have been booked and price which is 7 multiplied by number of seats that were booked.

# Recommendation
To get movie recommendation for client I collect booking data by username and count how many times each genre was watched. Then I get percentage of watched movie by dividing amount of users bookings by times the genre was watched.

To calculate the recommendation I iterate through all movies, taking its genres. I get genre percentage from stored info, sum them and divide by number of genres in the movie.
Fir example:
If I watched two movies
1. Comedy, Drama, Action
2. Drama, Thriller, Action

comedy - watched 1 time so 1 / 2 = 0.5 = 50%
drama = watched 2 times so 2 / 2 = 1 = 100%
action = watched 2 times so 2 / 2 = 1 = 100%
thriller = watched 1 time so 1 / 2 = 0.5 = 50%

and I want to calculate percentage for movie thats genres are comedy, drama and romance
(comedy 50 + drama 100 + romance 0) / 3 = 150 / 3 = 50%

50% is the recommendation rate for this movie


# Api
I receive IMDb rating by making api request. Request is made by movie name and inserted as rating value of the movie

# Docker
I have database tables and values inserted to docker container, there is no need to install anything






