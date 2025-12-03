# Project-7-
Contact book
#include <stdio.h>

struct Contact {
    char name[30];
    char phone[15];
};

int main() {
    struct Contact c[50];
    int choice, count = 0;

    while (1) {
        printf("\n--- Contact Book ---\n");
        printf("1. Add Contact\n");
        printf("2. View Contacts\n");
        printf("3. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        if (choice == 1) {
            printf("Enter name: ");
            scanf("%s", c[count].name);

            printf("Enter phone: ");
            scanf("%s", c[count].phone);

            count++;
            printf("Contact added!\n");
        }

        else if (choice == 2) {
            printf("\n--- Saved Contacts ---\n");

            for (int i = 0; i < count; i++) {
                printf("%d. %s - %s\n", i + 1, c[i].name, c[i].phone);
            }
        }

        else if (choice == 3) {
            printf("Exiting...\n");
            break;
        }

        else {
            printf("Invalid choice! Try again.\n");
        }
    }

    return 0;
}
