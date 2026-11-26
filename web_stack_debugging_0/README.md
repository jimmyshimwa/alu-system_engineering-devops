# web_stack_debugging_0

This project is the first of the webstack debugging series. A broken webstack runs in a Docker container, and the goal is to find out what is wrong, fix it by hand, and then write a Bash script that brings it to a working state.

## Files

- `0-give_me_a_page`: Bash script that fixes Apache so that it runs and returns a page containing Hello Holberton when the root of the container is queried.

## How to debug

1. Start the container and connect to it.
2. Query the root of the web server with curl and read the error.
3. Check that the web server is running and listening on port 80.
4. Fix the problem from the command line, then copy the commands into the Bash script.
