# ass-4
1. Program to reverse an array (C)
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int i, temp, n = 5;

    for (i = 0; i < n / 2; i++) {
        temp = arr[i];
        arr[i] = arr[n - i - 1];
        arr[n - i - 1] = temp;
    }

    printf("Reversed array:\n");
    for (i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }

    return 0;
}

2. Program to find the sum of all elements in an array (C)
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int i, sum = 0;

    for (i = 0; i < 5; i++) {
        sum += arr[i];
    }

    printf("Sum of array elements = %d", sum);
    return 0;
}

3. Program to find maximum and minimum in an array (C)
#include <stdio.h>

int main() {
    int arr[5] = {10, 5, 30, 2, 50};
    int i, max, min;

    max = min = arr[0];

    for (i = 1; i < 5; i++) {
        if (arr[i] > max)
            max = arr[i];
        if (arr[i] < min)
            min = arr[i];
    }

    printf("Maximum = %d\n", max);
    printf("Minimum = %d", min);

    return 0;
}

4. Difference between for loop and for-each loop
Feature	for loop	for-each loop
Control	Uses index (counter-based)	Directly accesses elements
Modification	Can modify elements using index	Cannot modify original elements directly
Flexibility	More flexible	Less flexible
Index access	Yes	No
