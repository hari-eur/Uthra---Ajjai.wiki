
1.write a program which covers all control statements, switch case syntax and its functionality.
 Program statement : 
                1. User should be able to view list of banks.
                2. User should be able select a bank and to view its Banking operation and its various account details (Savings, Current, demat)
                3. User should be able to list all the benefits of chosen account (interest etc).












2. Write a program to print full, inverted, half pyramid(rows = 7) using while and for loop(nested)

#include<stdio.h>
int main()
{
int i=0,j=0,n;

scanf("%d",&n);
while(i<=n)
{
    j=0;
    while(j<=i)
    {
printf("* ");
j++;
}
printf("\n");
i++;
}
return 0;

}


#include <stdio.h>
//Inverted pyramid
int main()
{
int i=0,j=0, n;

scanf("%d",&n);
i=n;
while(i>0)
{
     j=0;
     while(j<=(2*n)-1)
     {

      if(j>=(n-(i-1)) && j<=(n+(i-1)))
      {
       printf("*");
      }
      else
      {
       printf(" ");
      }
     j++;
     }
     printf("\n");
     i--;   
 }
}

#include<stdio.h>
int main()
{
    int i=0,j=0,n;

    scanf("%d",&n);
    while(i<n)
    {
        j=0;
        
            while(j<=(2*n)-1)
            {
            if(j>=(n-(i-1))&&j<=(n+(i-1)))
            {
                printf("*");
            }
            else
            {
                printf(" ");
            }
            
            j++;
        }
        i++;
        printf("\n");
    }
    return 0;
}


#include<stdio.h>
int main()
{
    int i=0,j=0,n;
    scanf("%d",&n);
    while(i<n)
    {
        j=0;
        
            while(j<=(2*n)-1)
            {
            if(j>=(n-(i-1))&&j<=(n+(i-1)))
            {
                printf("*");
            }
            else
            {
                printf(" ");
            }
            
            j++;
        }
        i++;
        printf("\n");
    }
    return 0;
}


#include<stdio.h>
int main()
{
    int i=0,j=0,n;
    scanf("%d",&n);
    while(i<n)
    {
        j=0;
        
            while(j<=(2*n)-1)
            {
            if(j>=(n-(i-1))&&j<=(n+(i-1)))
            {
                printf("*");
            }
            else
            {
                printf(" ");
            }
            
            j++;
        }
        i++;
        printf("\n");
    }
    return 0;
}

#include<stdio.h>
int main()
{
    int i=0,j=0,n;
    scanf("%d",&n);
    while(i<n)
    {
        j=0;
        
            while(j<=(2*n)-1)
            {
            if(j>=(n-(i-1))&&j<=(n+(i-1)))
            {
                printf("*");
            }
            else
            {
                printf(" ");
            }
            
            j++;
        }
        i++;
        printf("\n");
    }
    return 0;
}