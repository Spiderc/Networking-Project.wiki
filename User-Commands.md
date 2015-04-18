**Implemented**

All commands go into the userInputQueue which are then handled in the main loop.

* help: prints out all commands with a short description
* query (string): queries the peer community for the string
* create thread (int): creates <int> number of threads
* count threads: returns the number of active threads
* stop thread (int): stops <int> number of threads
* join: command to join the peer community, if already in the community says so
* leave: command to leave the peer community, if not in the community says so
* exit: quits the program
* ((anything else)): prints an error message