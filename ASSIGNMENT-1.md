

Edit the following code snippets with suitable operators to get the desired (provided) outputs.

* Arithmetic Operators

#include <stdio.h>
int main()
{
  
    int a = 9,b = 4, c;
    
    c = a+b;
    printf("a+b = %d \n",c);
    c = a-b;
    printf("a-b = %d \n",c);
    c = a*b;
    printf("a*b = %d \n",c);
    c = a/b;
    printf("a/b = %d \n",c);
    c = a%b;
    printf("a%b = %d \n",c);
    
    return 0;
}

Expected Output:

a+b = 13

a-b = 5

a*b = 36

a/b = 2

a%b = 1

* Increment and Decrement Operators

#include <stdio.h>
int main()
{
    int a = 10, b = 100;
    float c = 10.5, d = 100.5;

    printf("++a = %d \n", ++a);
    printf("--b = %d \n", --b);
    printf("++c = %f \n", ++c);
    printf("--d = %f \n", --d);

    return 0;
}

Expected Output:

++a = 11

--b = 99

++c = 11.500000

--d = 99.500000

* Assignment Operators

#include <stdio.h>
int main()
{
    int a = 5, c;

    c = a;     
    printf("c = %d\n", c);
    c += a;      
    printf("c = %d\n", c);
    c -= a;     
    printf("c = %d\n", c);
    c *= a;     
    printf("c = %d\n", c);
    c /= a;    
    printf("c = %d\n", c);
    c %= a;     
    printf("c = %d\n", c);

    return 0;
}

Expected Output

c = 5 

c = 10 

c = 5 

c = 25 

c = 5 

c = 0

* Relational Operators

Note: Same output value can be obtained by using different relational operator. Use different operators for each output.

#include <stdio.h>
int main()
{
    int a = 5, b = 5, c = 10;

    printf("%d == %d is %d \n", a, b, a ==b);
    printf("%d == %d is %d \n", a, c, a == c);
    printf("%d != %d is %d \n", a, b, a != b);
    printf("%d > %d is %d \n", a, c, a > c);
    printf("%d < %d is %d \n", a, b, a < b);
    printf("%d <= %d is %d \n", a, c, a <= c);
    printf("%d > %d is %d \n", a, b, a > b);
    printf("%d != %d is %d \n", a, c, a != c);
    printf("%d >= %d is %d \n", a, b, a >= b);
    printf("%d >= %d is %d \n", a, c, a >= c);
    printf("%d <= %d is %d \n", a, b, a <= b);
    printf("%d < %d is %d \n", a, c, a < c);
    return 0;
}

Expected Output

5 == 5 is 1

5 == 10 is 0

5 != 5 is 0

5 > 10 is 0

5 < 5 is 0

5 <= 10 is 1

5 > 5 is 0


5 != 10 is 1

5 >= 5 is 1

5 >= 10 is 0

5 <= 5 is 1

5 < 10 is 1

* Logical / Bitwise Operators
Write a C program to demonstrate working of different logical / bitwise operators and their combinations.

#include <stdio.h>
int main()
{
    
    int a = 12, b = 20;
    printf(" a AND b = %d\n", a & b);
    printf(" a OR b = %d\n", a | b);
    printf(" a XOR b = %d\n", a ^ b);
    printf(" COMPLEMENT a = %d\n", ~12);
    printf(" a RIGHT SHIFT 4times = %d\n",a>>4 );
    printf(" b LEFT SHIFT 8times = %d\n",b<<8 );
    
    return 0;
}

Output:
 
a AND b = 4
 
a OR b = 28

a XOR b = 24
 
COMPLEMENT a = -13
 
a RIGHT SHIFT 4times = 0
 
b LEFT SHIFT 8times = 5120


* Size of Operators
Write a program to calculate the size of different data types.
Example Output: Size of int = x bytes

#include <stdio.h>

int main() 
{

    printf("The size of short int: %ld bytes\n", sizeof(short int));
    printf("The size of unsigned short int: %ld bytes\n", sizeof(unsigned short int));
    printf("The size of unsigned int: %ld bytes\n", sizeof(unsigned int));
    printf("The size of int: %ld bytes\n", sizeof(int));
    printf("The size of long int: %ld bytes\n", sizeof(long int));
    printf("The size of unsigned long int: %ld bytes\n", sizeof(unsigned long int));
    printf("The size of long long int: %ld bytes\n", sizeof(long long int));
    printf("The size of unsigned long long int: %ld bytes\n", sizeof(unsigned long long int));
    printf("The size of signed char: %ld byte\n", sizeof(signed char));
    printf("The size of unsigned char: %ld byte\n", sizeof(unsigned char));
    printf("The size of char: %ld byte\n", sizeof(char));
    printf("The size of float: %ld bytes\n", sizeof(float));
    printf("The size of double: %ld bytes\n", sizeof(double));
    printf("The size of long double: %ld bytes\n", sizeof(long double));

    return 0;
}

OUTPUT:


The size of short int: 2 bytes

The size of unsigned short int: 2 bytes

The size of unsigned int: 4 bytes

The size of int: 4 bytes

The size of long int: 8 bytes

The size of unsigned long int: 8 bytes

The size of long long int: 8 bytes

The size of unsigned long long int: 8 bytes

The size of signed char: 1 byte

The size of unsigned char: 1 byte

The size of char: 1 byte

The size of float: 4 bytes

The size of double: 8 bytes

The size of long double: 16 bytes


