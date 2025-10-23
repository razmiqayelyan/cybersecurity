#include<stdio.h>

int main() {
    int i;
    int buffer[8]; // Buffer size is 8
    int num;

    printf("\nEnter number of integers:");
    scanf("%d", &num); // Reads how many numbers the user wants to enter

    // Read into array section
    printf("\nEnter the values :");
    for (i = 0; i < num; i++) { // Loop runs 'num' times
        scanf("%d", &buffer[i]); // Reads integers into the buffer
    }

    // Print the array of integers
    for (i = 0; i < num; i++) {
        printf("\nbuffer[%d] = %d", i, buffer[i]);
    }

    return (0);
}
