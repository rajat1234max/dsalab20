#include <stdio.h>

int main() {
    int A[2][3] = {{0,5,0},{3,0,0}};
    int B[2][3] = {{0,2,0},{0,4,0}};
    int S[2][3], T[3][2];

    int i, j;

    printf("Matrix A:\n");
    for(i=0; i<2; i++) {
        for(j=0; j<3; j++)
            printf("%d ", A[i][j]);
        printf("\n");
    }

    printf("\nTranspose of A:\n");
    for(i=0; i<2; i++) {
        for(j=0; j<3; j++)
            T[j][i] = A[i][j];
    }

    for(i=0; i<3; i++) {
        for(j=0; j<2; j++)
            printf("%d ", T[i][j]);
        printf("\n");
    }

    printf("\nMatrix B:\n");
    for(i=0; i<2; i++) {
        for(j=0; j<3; j++)
            printf("%d ", B[i][j]);
        printf("\n");
    }

    printf("\nSum of A + B:\n");
    for(i=0; i<2; i++) {
        for(j=0; j<3; j++) {
            S[i][j] = A[i][j] + B[i][j];
            printf("%d ", S[i][j]);
        }
        printf("\n");
    }
PROGRAM3:
#include <stdio.h>
#define MAX 20

int stack[MAX], top = -1;

void push()
{
    int x;
    if(top == MAX-1)
        printf("\nStack Overflow!");
    else
    {
        printf("Enter element: ");
        scanf("%d", &x);
        stack[++top] = x;
        printf("%d pushed into stack", x);
    }
}

void pop()
{
    if(top == -1)
        printf("\nStack Underflow!");
    else
        printf("\nDeleted element: %d", stack[top--]);
}

void display()
{
    int i;
    printf("\n--- Stack Status ---");
    printf("\nMaximum Size: %d", MAX);
    printf("\nCurrent Size: %d", top+1);
    printf("\nTop Index: %d", top);

    if(top == -1)
        printf("\nStack is Empty");
    else
    {
        printf("\nStack elements (Top to Bottom):\n");
        for(i=top; i>=0; i--)
        {
            if(i == top)
                printf("| %d | <-- TOP\n", stack[i]);
            else
                printf("| %d |\n", stack[i]);
        }
    }
}

int main()
{
    int ch;
    do
    {
        printf("\n\n========== STACK MENU ==========");
        printf("\n1. Push an Element");
        printf("\n2. Pop an Element");
        printf("\n3. Display Stack");
        printf("\n4. Exit");
        printf("\nEnter your choice: ");
        scanf("%d", &ch);

        switch(ch)
        {
            case 1: push(); break;
            case 2: pop(); break;
            case 3: display(); break;
            case 4: printf("\nExiting program..."); break;
            default: printf("\nInvalid choice!");
        }
    } while(ch != 4);

    return 0;
}

PROGRAM4:
#include <stdio.h>
#define MAX 3

int queue[MAX], front = -1, rear = -1;

void addJob()
{
    int job;
    if(rear == MAX-1)
        printf("\nQueue Overflow!");
    else
    {
        printf("Enter print job number: ");
        scanf("%d", &job);

        if(front == -1)
            front = 0;

        queue[++rear] = job;
        printf("Print job %d added successfully.", job);
    }
}

void processJob()
{
    if(front == -1)
        printf("\nQueue Underflow!");
    else
    {
        printf("\nProcessing print job %d", queue[front++]);

        if(front > rear)
            front = rear = -1;
    }
}

void displayCount()
{
    if(front == -1)
        printf("\nNumber of print jobs waiting: 0");
    else
        printf("\nNumber of print jobs waiting: %d", rear-front+1);
}

int main()
{
    int ch;
    do
    {
        printf("\n\n--- PRINTER QUEUE MENU ---");
        printf("\n1. Add Print Job");
        printf("\n2. Process Print Job");
        printf("\n3. Display Number of Waiting Jobs");
        printf("\n4. Exit");
        printf("\nEnter your choice: ");
        scanf("%d", &ch);

        switch(ch)
        {
            case 1: addJob(); break;
            case 2: processJob(); break;
            case 3: displayCount(); break;
            case 4: printf("\nExiting Printer Queue Program."); break;
            default: printf("\nInvalid choice!");
        }
    } while(ch != 4);

    return 0;
}

PROGRAM 5:
#include <stdio.h>
#include <stdlib.h>

struct node {
    int co, pow;
    struct node *next;
};

struct node *readpoly() {
    struct node *h, *t, *n;
    int d;

    h = malloc(sizeof(struct node));
    h->next = h;
    t = h;

    printf("Enter degree: ");
    scanf("%d", &d);

    for (int i = 0; i <= d; i++) {
        n = malloc(sizeof(struct node));
        printf("Enter coefficient and power: ");
        scanf("%d%d", &n->co, &n->pow);
        t->next = n;
        t = n;
    }
    t->next = h;
    return h;
}

void display(struct node *h) {
    struct node *t = h->next;
    while (t != h) {
        printf("%dx^%d ", t->co, t->pow);
        t = t->next;
    }
    printf("\n");
}

struct node *add(struct node *a, struct node *b) {
    struct node *h, *t, *n, *p, *q;
    h = malloc(sizeof(struct node));
    h->next = h;
    t = h;
    p = a->next;
    q = b->next;

    while (p != a && q != b) {
        n = malloc(sizeof(struct node));

        if (p->pow == q->pow) {
            n->co = p->co + q->co;
            n->pow = p->pow;
            p = p->next;
            q = q->next;
        } else if (p->pow > q->pow) {
            *n = *p;
            p = p->next;
        } else {
            *n = *q;
            q = q->next;
        }

        t->next = n;
        t = n;
    }

    while (p != a) {
        n = malloc(sizeof(struct node));
        *n = *p;
        t->next = n;
        t = n;
        p = p->next;
    }

    while (q != b) {
        n = malloc(sizeof(struct node));
        *n = *q;
        t->next = n;
        t = n;
        q = q->next;
    }

    t->next = h;
    return h;
}

int main() {
    struct node *p1, *p2, *sum;

    printf("Enter POLY1:\n");
    p1 = readpoly();

    printf("Enter POLY2:\n");
    p2 = readpoly();

    sum = add(p1, p2);

    printf("POLY1: ");
    display(p1);

    printf("POLY2: ");
    display(p2);

    printf("POLYSUM: ");
    display(sum);

    return 0;
}
PROGRAM6:
#include <stdio.h>
#include <stdlib.h>

struct node {
    int data;
    struct node *left, *right;
};

struct node *insert(struct node *root, int x) {
    struct node *n = malloc(sizeof(struct node));
    n->data = x;
    n->left = n->right = NULL;

    if (root == NULL)
        return n;

    struct node *q[100], *t;
    int f = 0, r = 0;
    q[r++] = root;

    while (f < r) {
        t = q[f++];

        if (t->left == NULL) {
            t->left = n;
            return root;
        }
        q[r++] = t->left;

        if (t->right == NULL) {
            t->right = n;
            return root;
        }
        q[r++] = t->right;
    }
    return root;
}

void preorder(struct node *r) {
    if (r) {
        printf("%d ", r->data);
        preorder(r->left);
        preorder(r->right);
    }
}

void inorder(struct node *r) {
    if (r) {
        inorder(r->left);
        printf("%d ", r->data);
        inorder(r->right);
    }
}

void postorder(struct node *r) {
    if (r) {
        postorder(r->left);
        postorder(r->right);
        printf("%d ", r->data);
    }
}

int main() {
    struct node *root = NULL;
    int ch, n, x;

    do {
        printf("\n1.Create  2.Preorder  3.Inorder");
        printf("\n4.Postorder  5.Exit\nChoice: ");
        scanf("%d", &ch);

        switch (ch) {
        case 1:
            printf("Enter number of nodes: ");
            scanf("%d", &n);
            for (int i = 0; i < n; i++) {
                scanf("%d", &x);
                root = insert(root, x);
            }
            break;
        case 2: preorder(root); break;
        case 3: inorder(root); break;
        case 4: postorder(root); break;
        }
    } while (ch != 5);

    return 0;
}



    return 0;
}
