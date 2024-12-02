In C, the if statement is a fundamental control structure used to execute a block of code conditionally.

Syntax
Basic if Statement:

Copy code
if (condition) {
    // Code to execute if condition is true
}
Example:

Copy code
#include <stdio.h>

int main() {
    int age = 20;

    if (age >= 18) {
        printf("You are eligible to vote.\n");
    }

    return 0;
}


if-else Statement:
The if-else statement lets you specify an alternative block of code to execute if the condition is false.

Syntax:

Copy code
if (condition) {
    // Code to execute if condition is true
} else {
    // Code to execute if condition is false
}
Example:

Copy code
#include <stdio.h>

int main() {
    int num = 5;

    if (num % 2 == 0) {
        printf("The number is even.\n");
    } else {
        printf("The number is odd.\n");
    }

    return 0;
}
if-else if-else Statement:
The if-else if-else structure allows you to evaluate multiple conditions in sequence.

Syntax:

Copy code
if (condition1) {
    // Code for condition1
} else if (condition2) {
    // Code for condition2
} else {
    // Code if none of the above conditions are true
}
Example:

Copy code
#include <stdio.h>

int main() {
    int marks = 85;

    if (marks >= 90) {
        printf("Grade: A\n");
    } else if (marks >= 75) {
        printf("Grade: B\n");
    } else if (marks >= 50) {
        printf("Grade: C\n");
    } else {
        printf("Grade: F\n");
    }

    return 0;
}
Nested if Statements:
You can nest one if statement inside another to check multiple levels of conditions.

Example:

Copy code
#include <stdio.h>

int main() {
    int num = 25;

    if (num > 0) {
        if (num % 5 == 0) {
            printf("The number is positive and divisible by 5.\n");
        }
    }

    return 0;
}

Notes:
Curly Braces: They are optional for single statements but highly recommended for clarity:


Copy code
if (condition)
    printf("Single-line block.\n"); // Works without braces
Relational Operators: Use ==, !=, <, >, <=, >=.

Logical Operators: Combine conditions using && (and), || (or), ! (not).


In C, nested if statements are if statements placed inside the block of another if statement. This allows you to test multiple conditions in a hierarchical manner.

Syntax:
c
Copy code
if (condition1) {
    // Code for condition1 is true
    if (condition2) {
        // Code for condition2 is true (inside condition1's block)
    } else {
        // Code if condition2 is false
    }
} else {
    // Code if condition1 is false
}
Example 1: Basic Nested if
c
Copy code
#include <stdio.h>

int main() {
    int age = 20;
    int hasID = 1; // 1 means true, 0 means false

    if (age >= 18) {
        if (hasID) {
            printf("You can enter the club.\n");
        } else {
            printf("You need an ID to enter.\n");
        }
    } else {
        printf("You are too young to enter.\n");
    }

    return 0;
}
Output:
If age = 20 and hasID = 1: You can enter the club.
If age = 20 and hasID = 0: You need an ID to enter.
If age = 16: You are too young to enter.
Example 2: Nested if with Multiple Conditions
c
Copy code
#include <stdio.h>

int main() {
    int num = 15;

    if (num > 0) {
        printf("The number is positive.\n");

        if (num % 2 == 0) {
            printf("The number is even.\n");
        } else {
            printf("The number is odd.\n");
        }
    } else {
        printf("The number is not positive.\n");
    }

    return 0;
}
Output:
If num = 15:
csharp
Copy code
The number is positive.
The number is odd.
If num = -3: The number is not positive.
Notes:
Proper Indentation: Helps make the nested structure clear and readable.
Avoid Excessive Nesting: Too many levels of nested if can make your code hard to read and maintain. Consider using logical operators (&&, ||) to combine conditions where possible.
Alternative to Deep Nesting:
Instead of nesting, you can use logical operators for clarity:

c
Copy code
if (age >= 18 && hasID) {
    printf("You can enter the club.\n");
} else if (age >= 18) {
    printf("You need an ID to enter.\n");
} else {
    printf("You are too young to enter.\n");
}






