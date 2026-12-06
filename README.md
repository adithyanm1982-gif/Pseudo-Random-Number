# EX-NO-6-Pseudo-Random-Number

### DEVELOPER: ADITHYA N M
### REG NO: 212225040011

# AIM: 
Implementation of Pseudorandom Number Generation Using Standard library

# ALGORITHM:
Start the program and import the required libraries.
Seed the random number generator using the current time(i.e) rand(time(0));
Get the number of randon number to generate.
Pass the value for number of iterations and print the numbers.
End the program.

# PROGRAM:
```
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int n, i;

    srand(time(0));

    printf("DEVELOPER: ADITHYA N M\n");
    printf("Enter the number of random numbers to generate: ");
    scanf("%d", &n);

    printf("\nGenerating %d pseudorandom numbers:\n", n);
    printf("---------------------------------------\n");

    for (i = 0; i < n; i++) {
        printf("Random Number %d: %d\n", i + 1, rand());
    }

    printf("---------------------------------------\n");
    printf("Program finished successfully.\n");

    return 0;
}
```
# OUTPUT:
<img width="477" height="280" alt="image" src="https://github.com/user-attachments/assets/ab89acc9-a496-4950-a16b-59366a60d911" />

# RESULT:
Thus Pseudorandom Number Generation Using Standard library is implemented successfully.
