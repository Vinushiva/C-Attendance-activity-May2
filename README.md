# C Programming Assignment

**Name:** S JAGANDRA VINU SIVA
**Course:** B.E CSE 
**Subject:** C Programming

---

## 1. Prime Numbers Between Two Limits

### Code:

```c
#include <stdio.h>

int main() {
    int start, end, i, j, isPrime;

    scanf("%d %d", &start, &end);

    for(i = start; i <= end; i++) {
        if(i < 2) continue;

        isPrime = 1;
        for(j = 2; j <= i/2; j++) {
            if(i % j == 0) {
                isPrime = 0;
                break;
            }
        }

        if(isPrime)
            printf("%d ", i);
    }

    return 0;
}
```

### Output:

```
Input: 10 20
11 13 17 19
```

---

## 2. Count Number of Digits

### Code:

```c
#include <stdio.h>

int main() {
    int num, count = 0;

    scanf("%d", &num);

    if(num == 0)
        count = 1;

    while(num != 0) {
        count++;
        num /= 10;
    }

    printf("Number of digits = %d", count);

    return 0;
}
```

### Output:

```
Input: 12345
Number of digits = 5
```

---

## 3. Print Alphabet 'S' in n x n Matrix

### Code:

```c
#include <stdio.h>

int main() {
    int n, i, j;

    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        for(j = 0; j < n; j++) {
            if(i == 0 || i == n/2 || i == n-1 ||
               (i < n/2 && j == 0) ||
               (i > n/2 && j == n-1))
                printf("*");
            else
                printf(" ");
        }
        printf("\n");
    }

    return 0;
}
```

### Output:

```
Input: 5
*****
*    
*****
    *
*****
```

---

## 4. Pyramid Pattern

### Code:

```c
#include <stdio.h>

int main() {
    int i, j, space, rows = 4;

    for(i = 1; i <= rows; i++) {
        for(space = 1; space <= rows - i; space++)
            printf(" ");

        for(j = 1; j <= (2*i - 1); j++)
            printf("*");

        printf("\n");
    }

    return 0;
}
```

### Output:

```
   *
  ***
 *****
*******
```

---

## 5. GCD of Two Numbers (Using Loop)

### Code:

```c
#include <stdio.h>

int main() {
    int a, b, i, gcd;

    scanf("%d %d", &a, &b);

    for(i = 1; i <= a && i <= b; i++) {
        if(a % i == 0 && b % i == 0)
            gcd = i;
    }

    printf("GCD = %d", gcd);

    return 0;
}
```

### Output:

```
Input: 12 18
GCD = 6
```

---
