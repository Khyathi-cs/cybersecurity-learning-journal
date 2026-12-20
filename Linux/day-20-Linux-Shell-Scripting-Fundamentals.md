Day 20 – Linux Shell Scripting Fundamentals

1. What is a Shell?

A shell is a program that accepts commands from users and passes them to the operating system.

2. What is Bash?

Bash stands for Bourne Again Shell. It is a commonly used Linux shell.

3. What is Shell Scripting?

Shell scripting means writing multiple Linux commands inside a file so that they can execute together.

It helps automate repetitive tasks.

4. Creating a Bash Script

Example:

#!/bin/bash

echo "Hello!"
echo "Welcome to Linux scripting"

- "#!/bin/bash" specifies the Bash interpreter.
- "echo" displays text.
- ".sh" is a common shell script extension.

5. Running a Bash Script

Method 1:

bash hello.sh

Method 2:

chmod +x hello.sh
./hello.sh

6. Variables in Bash

Variables store information.

Example:

name="Alice"
echo "Hello $name"

Remember:

- No spaces around "=" during assignment.
- Use "$" to access a variable's value.

7. Taking User Input

The "read" command accepts user input.

Example:

#!/bin/bash

echo "Enter your name:"
read name

echo "Welcome $name"

8. If-Else Conditions

Conditions allow scripts to make decisions.

Example:

#!/bin/bash

read -p "Enter your age: " age

if [ "$age" -ge 18 ]
then
    echo "Adult"
else
    echo "Minor"
fi

Common comparison operators:

Operator| Meaning
"-eq"| Equal to
"-ne"| Not equal to
"-gt"| Greater than
"-lt"| Less than
"-ge"| Greater than or equal to
"-le"| Less than or equal to

9. Importance in Cybersecurity

Shell scripting helps cybersecurity professionals:

- Automate repetitive tasks.
- Collect system information.
- Process log files.
- Search for suspicious activity.
- Create simple security tools.

10. What I Learned

- Meaning of shell and Bash.
- What shell scripting is.
- Creating and executing Bash scripts.
- Using echo and variables.
- Accepting user input with read.
- Using if-else conditions.
- Automating basic Linux commands.

Day 20 Status

Linux Shell Scripting Fundamentals – Learning in Progress.
