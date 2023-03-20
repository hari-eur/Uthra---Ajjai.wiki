1.
#include <stdio.h>

#define data "welcome"
#define data_1 "embedUR"
#define data_2 "chennai"

int main()
{
   
 printf("Welcome to %s\n",data);

 printf("Hello to %s: Welcome to %s\n",data_1,data_2);

}




2. 
#include <stdio.h>

int main()
{
    int m, n;
    scanf ("%d %d", &m, &n);
    int a[m][m];
    for(int i=0;i<m;i++){
        for(int j=0;j<m;j++){
            scanf("%d", & a[i][j]);
        }
    }
    for(int i=0;i<m;i++){
        for(int j=0;j<m;j++){
            if(a[i][j]== n){
                a[i][j]= a[i-1][j];
            }
        }
    }
    for(int i=0;i<m;i++){
        for(int j=0;j<m;j++){
            printf("%d",a[i][j]);
        }
        printf("\n");
    }
    
}



3.#include <stdio.h>
#include <string.h>

void sort (char *string){
    
    int i, j;
    char temp;
   int n = strlen(string);

   
   for (i = 0; i < n-1; i++) {
      for (j = i+1; j < n; j++) {
         if (string[i] > string[j]) {
            temp = string[i];
            string[i] = string[j];
            string[j] = temp;
         }
      }
   }
   
   printf( "%s", string);
}

int main()
{
    char a[60];
    scanf("%s", a);
    int k=0;
    char b[10];
    int j=0;
    while(k<60){
    b[10];
    if(j) sort(b);
    j=0;
    while (k< 60 && a[k]< 64){
        b[j++]= a[k];
        k++;
        
    }
    sort(b);
    b[10];
    j=0;
    while (k< 60 && a[k]>64){
        b[j++]= a[k];
        k++;
        
    }}
    if(j) sort(b);
}
