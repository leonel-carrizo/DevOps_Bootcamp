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

Execute the command it will ask you to introduce your password when needed.

To get the specific Java version you will need: `java -version`, this output
all the content in the terminal.
Java by default send its output to the `STD 2 or Standard Error` so we need to
use `2>&1` that is a way to tell the terminal that sent diver the output to
the `STD 1 or Standard Output`

The script very either Java is installed. If it is not installed, try to install
it, updating the package manager packages. At this point it will ask to introduce
your `sudo` password. I will install Java LTS and will prompt the proper messages.
After the installation it will checks again if Java was installed.

If the scrip find a Java version installed it will checks if it is an old version
lesser than 11, and it will ask the user if want to install the LTS version as
it has found the old one.

If the version installed is grater than 11 it will tell the user the specific
version that is installed.

The scrip will compare the version using `awk` command to obtain just the first
digit of the version number. For that `VERSION=$(java -version 2>&1 | head -1 | awk -F'"' '{print $2}')`
save the version (E.g 11.0.1r and then `MAJOR=$(echo "$VERSION" | awk -F'.' '{print $1}')`
Save just 11. And this is the number used to compare it with the installed
version if it is found.
