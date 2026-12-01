# DSA-node-code-using-linked-list
Menu-driven Singly Linked List implementation in C featuring insertion, deletion, and traversal using pointers and dynamic memory allocation.
#include <stdio.h>
#include <stdlib.h>

struct node
{
    int data;
    struct node *link;
};

struct node *head = NULL;

void insert_begin()
{
    struct node *newnode;
    newnode = malloc(sizeof(struct node));

    printf("Enter data: ");
    scanf("%d", &newnode->data);

    newnode->link = head;
    head = newnode;
}

void insert_end()
{
    struct node *newnode, *temp;
    newnode = malloc(sizeof(struct node));

    printf("Enter data: ");
    scanf("%d", &newnode->data);
    newnode->link = NULL;

    if (head == NULL)
    {
        head = newnode;
        return;
    }

    temp = head;

    while (temp->link != NULL)
        temp = temp->link;

    temp->link = newnode;
}

void insert_middle()
{
    struct node *newnode, *temp;
    int pos, i;

    newnode = malloc(sizeof(struct node));

    printf("Enter data: ");
    scanf("%d", &newnode->data);

    printf("Enter position: ");
    scanf("%d", &pos);

    if (pos < 1)
    {
        printf("Invalid position\n");
        free(newnode);
        return;
    }

    if (pos == 1)
    {
        newnode->link = head;
        head = newnode;
        return;
    }

    temp = head;

    for (i = 1; i < pos - 1 && temp != NULL; i++)
        temp = temp->link;

    if (temp == NULL)
    {
        printf("Invalid position\n");
        free(newnode);
        return;
    }

    newnode->link = temp->link;
    temp->link = newnode;
}

void delete_begin()
{
    struct node *temp;

    if (head == NULL)
    {
        printf("List is empty\n");
        return;
    }

    temp = head;
    head = head->link;
    free(temp);
}

void delete_end()
{
    struct node *temp;

    if (head == NULL)
    {
        printf("List is empty\n");
        return;
    }

    if (head->link == NULL)
    {
        free(head);
        head = NULL;
        return;
    }

    temp = head;

    while (temp->link->link != NULL)
        temp = temp->link;

    free(temp->link);
    temp->link = NULL;
}

void delete_middle()
{
    struct node *temp, *del;
    int pos, i;

    printf("Enter position: ");
    scanf("%d", &pos);

    if (head == NULL || pos < 1)
    {
        printf("Invalid position\n");
        return;
    }

    if (pos == 1)
    {
        delete_begin();
        return;
    }

    temp = head;

    for (i = 1; i < pos - 1 && temp != NULL; i++)
        temp = temp->link;

    if (temp == NULL || temp->link == NULL)
    {
        printf("Invalid position\n");
        return;
    }

    del = temp->link;
    temp->link = del->link;
    free(del);
}

void display()
{
    struct node *temp = head;

    if (head == NULL)
    {
        printf("List is empty\n");
        return;
    }

    printf("Linked List: ");

    while (temp != NULL)
    {
        printf("%d -> ", temp->data);
        temp = temp->link;
    }

    printf("NULL\n");
}

int main()
{
    int choice;

    while (1)
    {
        printf("\n1. Insert at beginning");
        printf("\n2. Insert at middle");
        printf("\n3. Insert at end");
        printf("\n4. Delete at beginning");
        printf("\n5. Delete any node");
        printf("\n6. Delete at end");
        printf("\n7. Display");
        printf("\n8. Exit");

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1: insert_begin(); break;
            case 2: insert_middle(); break;
            case 3: insert_end(); break;
            case 4: delete_begin(); break;
            case 5: delete_middle(); break;
            case 6: delete_end(); break;
            case 7: display(); break;
            case 8: return 0;
            default: printf("Invalid choice\n");
        }
    }
}
