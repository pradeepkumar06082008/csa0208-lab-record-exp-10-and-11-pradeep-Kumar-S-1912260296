# csa0208-lab-record-exp-10-and-11-pradeep-Kumar-S-1912260296
exp 10

#include <stdio.h>

int main()
{
    int number, digit;
    int sum = 0, product = 1;
    int difference;

    printf("Enter an integer: ");
    scanf("%d", &number);

    if (number < 0)
        number = -number;

    if (number == 0)
    {
        sum = 0;
        product = 0;
    }
    else
    {
        while (number > 0)
        {
            digit = number % 10;
            sum = sum + digit;
            product = product * digit;
            number = number / 10;
        }
    }

    difference = product - sum;

    printf("Sum of digits = %d\n", sum);
    printf("Product of digits = %d\n", product);
    printf("Product - Sum = %d\n", difference);

    return 0;
}




exp 11

#include <stdio.h>

int main()
{
    int a, b, largest;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    largest = (a > b) ? a : b;

    printf("The largest number is %d\n", largest);

    return 0;
}