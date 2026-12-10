# EXERCISE 2: Bash Script - Install Java

Write a bash script using Vim editor that installs the latest java version and
checks whether java was installed successfully by executing a java -version
command.

After installation command, it checks 3 conditions:

1. whether java is installed at all
2. whether an older Java version is installed (java version lower than 11)
3. whether a java version of 11 or higher was installed
It prints relevant informative messages for all 3 conditions. Installation was
successful if the 3rd condition is met and you have Java version 11 or higher
available.

Hint: The awk command helps process text by letting you extract specific parts
of each line, using spaces or other characters as dividers between those parts

---

## Script to install Java

```bash

#!/usr/bin/env bash

VERSION=""
MAJOR=""

is_installed () {
        VERSION=$(java -version 2>&1 | head -1 | awk -F'"' '{print $2}')
        if [[ -z "$VERSION" ]]; then
                return 1
        fi
        MAJOR=$(echo "$VERSION" | awk -F'.' '{print $1}')
        return 0
}

run_command () {
        sudo apt update > /dev/null &&
        echo "Installing the LTS Java version..." &&
        echo ""  
        sudo apt install -y default-jre > /dev/null   
        if is_installed; then 
                echo "Java $VERSION was successfully installed."
        else
                echo "Something went wrong during the installation, Java was not installed."
                exit 1   
        fi 
}
 
install_java () { 
        if ! is_installed; then
                echo "Java was not found in the system."
                echo ""
                run_command
        elif [ "$MAJOR" -lt 11 ]; then
                echo "The old Java version $VERSION was found"
                read -p "Do you want to install Java LTS? (Y/N): " ANSWER
                if [[ "$ANSWER" == "Y" || "$ANSWER" == "y" ]]; then
                        run_command
                fi
        else
                echo "Java $VERSION is installed."
        fi
}
                                                                                              
install_java  

```
