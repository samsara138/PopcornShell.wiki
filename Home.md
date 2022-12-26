# Welcome to the PopcornShell wiki!
Popcorn shell is a reverse shell project that aims to provide an undetectable, persistent and powerful tool to create reverse shells on Windows.
See how to run/compile the shell in Readme.md

# Introduction
Popcorn shell comes with 2 parts: the server part and the victim part
## Server side
The server should be hosted on the attacker's machine, where it will start listening for connections from any IP at a set port number. Once the victim executes the victim part application, it will connect to the server and establish a connection.
Then, the server can send commands to the victim, which the victim executes and returns the result. Moreover, there is a set of predefined functions that can be triggered with special commands. Such as trying to enable the SSH server on the victim side or taking a screenshot. Those functions can be triggered using special commands that start at '->', the '-> help' function will display all the special commands.

## Victim side
Once the victim part is executed, it will constantly try to connect to the server IP at a set port. Once the connection is established, the victim will receive commands and return its result.
The victim part could be compiled into a stealth application, where it will not prompt any GUI to hint the program is running. The victim program can also duplicate itself at hidden locations and enables itself to run at windows startup

