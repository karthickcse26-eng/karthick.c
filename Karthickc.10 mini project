#include <stdio.h>
#include <string.h>

struct Student
{
    int id;
    char name[50];
    char course[30];
    float marks;
    float income;
    float scholarship;
    char status[20];
};

int main()
{
    struct Student s[100];
    int n, i, choice;

    printf("STUDENT SCHOLARSHIP MANAGEMENT SYSTEM\n");

    printf("\nEnter number of students: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        printf("\nEnter Student ID: ");
        scanf("%d", &s[i].id);

        printf("Enter Student Name: ");
        scanf(" %49[^\n]", s[i].name);

        printf("Enter Course: ");
        scanf(" %29[^\n]", s[i].course);

        printf("Enter Percentage: ");
        scanf("%f", &s[i].marks);

        printf("Enter Annual Family Income: ");
        scanf("%f", &s[i].income);

        if(s[i].marks >= 60 && s[i].income <= 250000)
        {
            s[i].scholarship = 10000;
            strcpy(s[i].status, "Eligible");
        }
        else
        {
            s[i].scholarship = 0;
            strcpy(s[i].status, "Not Eligible");
        }
    }

    do
    {
        printf("\n\n===== MAIN MENU =====");
        printf("\n1. Display Student Details");
        printf("\n2. Search Student");
        printf("\n3. Scholarship Summary");
        printf("\n4. Exit");

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                printf("\n----- STUDENT DETAILS -----");

                for(i = 0; i < n; i++)
                {
                    printf("\n\nStudent ID: %d", s[i].id);
                    printf("\nName: %s", s[i].name);
                    printf("\nCourse: %s", s[i].course);
                    printf("\nPercentage: %.2f", s[i].marks);
                    printf("\nFamily Income: %.2f", s[i].income);
                    printf("\nScholarship Amount: Rs. %.2f",
                           s[i].scholarship);
                    printf("\nStatus: %s", s[i].status);
                }
                break;

            case 2:
            {
                int id, found = 0;

                printf("\nEnter Student ID: ");
                scanf("%d", &id);

                for(i = 0; i < n; i++)
                {
                    if(s[i].id == id)
                    {
                        printf("\nStudent Found!");
                        printf("\nName: %s", s[i].name);
                        printf("\nCourse: %s", s[i].course);
                        printf("\nStatus: %s", s[i].status);
                        printf("\nScholarship: Rs. %.2f",
                               s[i].scholarship);
                        found = 1;
                        break;
                    }
                }

                if(found == 0)
                    printf("\nStudent Not Found!");

                break;
            }

            case 3:
            {
                int eligible = 0, notEligible = 0;
                float total = 0;

                for(i = 0; i < n; i++)
                {
                    if(s[i].scholarship > 0)
                    {
                        eligible++;
                        total += s[i].scholarship;
                    }
                    else
                    {
                        notEligible++;
                    }
                }

                printf("\nTotal Students: %d", n);
                printf("\nEligible Students: %d", eligible);
                printf("\nNot Eligible Students: %d",
                       notEligible);
                printf("\nTotal Scholarship Amount: Rs. %.2f",
                       total);

                break;
            }

            case 4:
                printf("\nThank You!");
                break;

            default:
                printf("\nInvalid Choice!");
        }

    } while(choice != 4);

    return 0;
}
