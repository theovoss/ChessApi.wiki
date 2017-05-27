Where should logic go?

# ChessApi: 
This is the website for chess. It handles things like user logins, game UI, and all User Interface and User Experience concerns.

#Chess: 
This is defines all the rules for chess, what possible moves are, and provides a methods for the chess api to get all the data it needs. If there's issues with the chess logic, it's in here. This project also loads/dumps to a json object defining the current game state to be stored in the db in-between moves.
also see: https://github.com/theovoss/Chess/blob/develop/project_goals.md