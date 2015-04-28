**Implemented**

All commands go into the userInputQueue which are then handled in the main loop.

* alerts: gets the next alert
* find (string): asks the peer community for a list of resources with the string
* **help**: prints out all commands with a short description
* query (string): queries the peer community for the string
* createThread (int): creates <int> number of threads
* countThreads: returns the number of active threads
* stopThread (int): stops <int> number of threads
* join: command to join the peer community, if already in the community says so
* leave: command to leave the peer community, if not in the community says so
* exit: quits the program
* **((anything else))**: prints an error message