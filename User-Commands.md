**Implemented**

All commands go into the userInputQueue which are then handled in the main loop.

* help: prints out all commands with a short description
* query (string): queries the peer community for the string
* create thread (int): creates <int> number of threads
* count threads: returns the number of active threads
* stop thread (int): stops <int> number of threads
* ((anything else)): prints an error message