#include <stdio.h>

struct Time 
{
    
    unsigned int hours;
    unsigned int minutes;
    unsigned int seconds;
    unsigned int day;
    unsigned int month;
    unsigned int year;

};

main() 
{
   
    struct Time time;
    printf("Enter the time in the format (HH:MM:SS DD/MM/YYYY): ");
    scanf("%d:%d:%d %d/%d/%d", &time.hours, &time.minutes, &time.seconds, &time.day, &time.month, &time.year);
    printf("Time entered: %02d:%02d:%02d %02d/%02d/%04d\n", time.hours, time.minutes, time.seconds, time.day, time.month, time.year);
    printf("Sizeof struct Time: %zu bytes\n", sizeof(struct Time));

}

-----------------------------------------------------------------------------------------------------------------------------------------------

#include <stdio.h>
#include <stdlib.h>



int main(){
	
	char choice;
	char buffer[100];
	
	while(1){
		printf("\n1. Encrypy\n2. Decrypt\n3. exit\n");
		//scanf("%c",choice);
		choice = getchar();
		if(choice == 'E')
			{
				printf("\n Encrypion is selected");
				printf("\n enter file name to be encrypt : ");
				char filename[100];
				scanf("%s",filename);
				//printf("\n %s",filename);
				
				FILE *fptr = fopen(filename,"r+");
				if(fptr == NULL){
					printf("\n Error file opening");
					exit(4);
				}
				
				FILE *Dptr = fopen("decrypt_file.txt","w");
				if(fptr == NULL){
					printf("\n Error file opening");
					exit(4);
				}
				
				
				
				while(fgets(buffer,10,fptr) != NULL)
				{
					//printf("\noriginal : ");
					//fputs(buffer,stdout);
					//printf(" : encode : ");
					//fputs(buffer+1,stdout);
					for(int i=0;buffer[i]!='\0';i++){
						buffer[i] = buffer[i]+1;
						//printf("%c",buffer[i]);
					}
					fputs(buffer,stdout);
					fputs(buffer,Dptr);
				}
				
				fclose(fptr);
				fclose(Dptr);
			}
		else if(choice == 'D')
			{
				printf("\n Decryption i selected\n");
				FILE *fptr = fopen("decrypt_file.txt","r+");
				if(fptr == NULL){
					printf("\n Error file opening");
					exit(4);
				}
				
				while(fgets(buffer,10,fptr) != NULL)
				{
					for(int i=0;buffer[i]!='\0';i++){
						buffer[i] = buffer[i]-1;
						//printf("%c",buffer[i]);
					}
					fputs(buffer,stdout);
				}
				
				fclose(fptr);
			}
		else if(choice == 'Q')
			{
				printf("\n Exiting program");
				exit(4);
			}
			else
			{
				printf("\ninvalid selection ");
			}
		while((choice = getchar()) != '\n');
	}
	
	return 0;
}

-------------------------------------------------------------------------------------------------------------------------------------------------------------

#include <stdio.h>
#include <string.h>

#define MAX_STUDENTS 10
#define MAX_DEPARTMENTS 5

struct Student_Details {
    char name[50];
    char mailID[50];
    char mobile[15];
    float percentage;
};

struct Department {
    char name[50];
    struct Student_Details students[MAX_STUDENTS];
    int num_students;
    float total_average;
};

int main() {
    struct Department departments[MAX_DEPARTMENTS];
    int num_departments;
    float overall_average = 0;

    printf("Enter the number of departments: ");
    scanf("%d", &num_departments);

    for (int i = 0; i < num_departments; i++) {
        printf("\nEnter the name of department %d: ", i+1);
        scanf("%s", departments[i].name);

        printf("Enter the number of students in department %d: ", i+1);
        scanf("%d", &departments[i].num_students);

        for (int j = 0; j < departments[i].num_students; j++) {
            printf("\nEnter the name of student %d in department %d: ", j+1, i+1);
            scanf("%s", departments[i].students[j].name);

            printf("Enter the mailID of student %d in department %d: ", j+1, i+1);
            scanf("%s", departments[i].students[j].mailID);

            printf("Enter the mobile number of student %d in department %d: ", j+1, i+1);
            scanf("%s", departments[i].students[j].mobile);

            printf("Enter the percentage of student %d in department %d: ", j+1, i+1);
            scanf("%f", &departments[i].students[j].percentage);

            departments[i].total_average += departments[i].students[j].percentage;
        }

        departments[i].total_average /= departments[i].num_students;
        overall_average += departments[i].total_average;
    }

    overall_average /= num_departments;

    printf("\nDepartment-wise average percentages:\n");
    for (int i = 0; i < num_departments; i++) {
        printf("\nDepartment %d (%s) - Total Average: %.2f\n", i+1, departments[i].name, departments[i].total_average);
    }

    printf("\nOverall average percentage: %.2f\n", overall_average);

    return 0;
}