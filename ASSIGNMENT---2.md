
1.write a program which covers all control statements, switch case syntax and its functionality.
 Program statement : 
                1. User should be able to view list of banks.
                2. User should be able select a bank and to view its Banking operation and its various account details (Savings, Current, demat)
                3. User should be able to list all the benefits of chosen account (interest etc).

int main()
{   
    int Op,sav,curr;
    int opt;
    printf("Banks Available :\n");
    printf("1.Canara Bank\n");
    printf("2.TMB Bank \n");
    printf("3.State Bank of India \n");
    printf("HDFC Bank\n");
    
    printf("Choose  a bank with the following Number:\n");
    scanf("%d",&Op);
    
    switch(Op){
        case 1:
        {
            sav=1000;
            curr=500;
            printf("Welcome to canara Bank !!\n");
            printf("Enter a Banking Operation to Perform:\n");
            scanf("%d",&opt);
            if(opt==1){
                printf("Benefits:\n Joint Account!!\n Convenient Fund Transfer\n");
                printf("Savings\n Amount Available = %d",sav);
            }
            else if(opt==2){
                printf("Current :\n Amount Available = %d",curr);
            }
            
        else{
            printf("Thanks for Visting the bank");
        }
            break;
            
        case 2:
        {
            sav=10000;
            curr=5000;
            printf("Welcome to TMB Bank !!\n");
            printf("Enter a Banking Operation to Perform:\n");
            scanf("%d",&opt);
            if(opt==1){
                printf("Benefits:\n Joint Account!!\n Convenient Fund Transfer\n");
                printf("Savings\n Amount Available = %d",sav);
            }
            else if(opt==2){
                printf("Current :\n Amount Available = %d",curr);
            }
            
        else{
            printf("Thanks for Visting the bank");
        }
            break;
            
    }
    
    case 3:
        {
            sav=100;
            curr=50;
            printf("Welcome to SBI !!\n");
            printf("Enter a Banking Operation to Perform:\n");
            scanf("%d",&opt);
            if(opt==1){
                printf("Benefits:\n Joint Account!!\n Convenient Fund Transfer\n");
                printf("Savings\n Amount Available = %d",sav);
            }
            else if(opt==2){
                printf("Current :\n Amount Available = %d",curr);
            }
            
        else{
            printf("Thanks for Visting the bank");
        }
            break;
            
    }
    
    case 4:
        {
            sav=100;
            curr=50;
            printf("Welcome to HDFC Bank !!\n");
            printf("Enter a Banking Operation to Perform:\n");
            scanf("%d",&opt);
            if(opt==1){
                printf("Benefits:\n Joint Account!!\n Convenient Fund Transfer\n");
                printf("Savings\n Amount Available = %d",sav);
            }
            else if(opt==2){
                printf("Current :\n Amount Available = %d",curr);
            }
        else{
            printf("Thanks for Visting the bank");
        }
            break;
            
    }
    default:
        printf("Thamks for Banking with Us !!");
    
}

    } 

    return 0;
}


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