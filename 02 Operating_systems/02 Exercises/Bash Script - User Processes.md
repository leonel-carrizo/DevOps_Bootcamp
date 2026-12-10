# Bash Script - User Processes

## EXERCISE 3: User Processes
Write a bash script using Vim editor that checks all the processes running for
the current user (USER env var) and prints out the processes in console. Hint:
use ps aux command and grep for the user.

## EXERCISE 4: Bash Script - User Processes Sorted
Extend the previous script to ask for a user input for sorting the processes
output either by memory or CPU consumption, and print the sorted list.

## EXERCISE 5: Bash Script - Number of User Processes Sorted
Extend the previous script to ask additionally for user input about how many
processes to print. Hint: use head program to limit the number of outputs.

---

```bash
#!/usr/bin/env bash

SORT=""
read -p "Sort process by Memory or CPU? (m/c)?: " SORTBY

if [ -z "$SORTBY" ]; then
    echo -e "No order selected.\nDefault order will be shown.\n"
elif [ "$SORTBY" == "m" ]; then
    SORT="--sort=%mem"
elif [ "$SORTBY" == "c" ]; then
    SORT="--sort=%cpu"
else
    echo "Invalid Option."
    exit 1
fi

read -p "How many lines would you like to see?: " LINES

print_process () {
    if [ -z "$1" ] || [ "$1" -lt 0 ]; then
        echo -e "\nNo line number selected.\nDefault number of lines will be shown.\n"
        ps -u "$USER" -o user,pid,%mem,%cpu,command $SORT
    else
        LINES=$(($LINES + 1))
        ps -u "$USER" -o user,pid,%mem,%cpu,command $SORT | head -$LINES
    fi
}

print_process "$LINES"
```
