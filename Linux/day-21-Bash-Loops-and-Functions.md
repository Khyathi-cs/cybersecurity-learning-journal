Day 21 – Bash Loops and Functions

1. What is a Loop?

A loop repeats a block of code multiple times.

Loops help automate repetitive tasks and reduce manual work.

2. For Loop

A for loop repeats commands for each item in a list.

Example:

#!/bin/bash

for i in 1 2 3 4 5
do
    echo $i
done

Output:

1
2
3
4
5

Important keywords:

- "for" – starts the loop.
- "in" – introduces the list.
- "do" – starts the repeated commands.
- "done" – ends the loop.

3. While Loop

A while loop repeats commands as long as a condition is true.

Example:

#!/bin/bash

count=1

while [ $count -le 5 ]
do
    echo $count
    count=$((count + 1))
done

The counter increases by 1 each time.

4. Difference Between For and While Loops

For Loop| While Loop
Repeats over a list or sequence| Repeats while a condition is true
Useful when items are known| Useful when a stopping condition matters

5. What is a Function?

A function is a reusable block of code that performs a particular task.

Example:

#!/bin/bash

greet() {
    echo "Welcome to cybersecurity!"
}

greet

6. Functions with Parameters

Functions can receive information through parameters.

Example:

#!/bin/bash

greet() {
    echo "Hello $1"
}

greet Alice

- "$1" – first argument.
- "$2" – second argument.
- "$3" – third argument.

7. Combining Loops and Functions

Example:

#!/bin/bash

show_topic() {
    echo "Learning: $1"
}

for topic in Linux Networking Cybersecurity
do
    show_topic "$topic"
done

8. Cybersecurity Practical

Created a sample authentication log and used a Bash script to count failed login attempts.

Example:

count=$(grep -c "Failed password" auth.log)
echo "Failed login attempts: $count"

Expected output:

Failed login attempts: 3

9. Importance in Cybersecurity

- Automating repetitive security tasks.
- Checking multiple files.
- Analysing authentication logs.
- Counting failed login attempts.
- Organising reusable security scripts.

10. What I Learned

- Meaning of loops.
- For loop and while loop.
- Difference between for and while.
- Creating reusable functions.
- Passing parameters to functions.
- Combining loops and functions.
- Basic log analysis automation.

Day 21 Status

Bash Loops and Functions – Learning in Progress.
