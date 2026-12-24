PROGRAM 1:
    #include <stdio.h>
#include <ctype.h>
#include <string.h>
#define MAX 100
char stack[MAX];
int top = -1;
// Push operation
void push(char ch)
{
stack[++top] = ch;
}
// Pop operation
char pop()
{
return stack[top--];
}
// Check whether character is an operator
int isOperator(char ch)
{
return (ch == '+' || ch == '-' ||
ch == '*' || ch == '/' ||
ch == '%' || ch == '^');
}
// Return operator precedence

int precedence(char ch)
{
switch (ch)
{
case '^': return 3;
case '*':
case '/':
case '%': return 2;
case '+':
case '-': return 1;
default: return 0;
}
}
// Check matching brackets
int isMatching(char open, char close)
{
return (open == '(' && close == ')') ||
(open == '{' && close == '}') ||
(open == '[' && close == ']');
}
// Validate and convert infix to postfix
int convert(char infix[], char postfix[])
{
int i, j = 0;
int expectOperand = 1;
int len = strlen(infix);
top = -1;
for (i = 0; i < len; i++)
{
char ch = infix[i];
if (isspace(ch))
continue;
// Operand
if (isalnum(ch))
{
if (!expectOperand)
return 0;
postfix[j++] = ch;
expectOperand = 0;
}
// Opening bracket

else if (ch == '(' || ch == '{' || ch == '[')
{
if (!expectOperand)
return 0;
push(ch);
}
// Closing bracket
else if (ch == ')' || ch == '}' || ch == ']')
{
if (expectOperand)
return 0;
while (top != -1 &&
stack[top] != '(' &&
stack[top] != '{' &&
stack[top] != '[')
{
postfix[j++] = pop();
}
if (top == -1 || !isMatching(stack[top], ch))
return 0;
pop();
expectOperand = 0;
}
// Operator
else if (isOperator(ch))
{
if (expectOperand)
return 0;
while (top != -1 &&
(stack[top] == '^' ||
stack[top] == '*' ||
stack[top] == '/' ||
stack[top] == '%' ||
stack[top] == '+' ||
stack[top] == '-') &&
(precedence(stack[top]) > precedence(ch) ||
(precedence(stack[top]) == precedence(ch)
&& ch != '^')))
{
postfix[j++] = pop();
}

push(ch);
expectOperand = 1;
}
else
{
return 0;
}
}
// Expression cannot end with an operator
if (expectOperand)
return 0;
// Check for unmatched opening brackets
while (top != -1)
{
if (stack[top] == '(' ||
stack[top] == '{' ||
stack[top] == '[')
return 0;
postfix[j++] = pop();
}
postfix[j] = '\0';
return 1;
}
int main()
{
char infix[MAX], postfix[MAX];
printf("Enter an infix expression: ");
fgets(infix, MAX, stdin);
infix[strcspn(infix, "\n")] = '\0';
if (convert(infix, postfix))
{
printf("\nValid Expression");
printf("\nPostfix Expression: %s\n", postfix);
}
else
{
printf("\nInvalid Expression!\n");
}

return 0;
PROGRAM 4:
#include <stdio.h>
#include <stdlib.h>
// Structure of a BST node
struct Node
{
int key;
struct Node *left;
struct Node *right;
};
// Create a new node
struct Node* createNode(int value)
{
struct Node *newNode;
newNode = (struct Node*)malloc(sizeof(struct Node));
newNode->key = value;
newNode->left = NULL;
newNode->right = NULL;
return newNode;
}
// Insert a node into BST
struct Node* insert(struct Node *root, int value)
{
if (root == NULL)
return createNode(value);

if (value < root->key)
root->left = insert(root->left, value);
else if (value > root->key)
root->right = insert(root->right, value);
else
printf("Duplicate key not allowed!\n");
return root;
}
// Inorder Traversal
void inorder(struct Node *root)
{
if (root != NULL)
{
inorder(root->left);
printf("%d ", root->key);
inorder(root->right);
}
}
// Preorder Traversal
void preorder(struct Node *root)
{
if (root != NULL)
{
printf("%d ", root->key);
preorder(root->left);
preorder(root->right);
}
}
// Postorder Traversal
void postorder(struct Node *root)
{
if (root != NULL)
{
postorder(root->left);

postorder(root->right);
printf("%d ", root->key);
}
}
// Search for a key
struct Node* search(struct Node *root, int value)
{
if (root == NULL || root->key == value)
return root;
if (value < root->key)
return search(root->left, value);
return search(root->right, value);
}
// Main Function
int main()
{
struct Node *root = NULL;
struct Node *result;
int choice, value;
while (1)
{
printf("\n\n===== BINARY SEARCH TREE =====");
printf("\n1. Insert");
printf("\n2. Inorder Traversal");
printf("\n3. Preorder Traversal");
printf("\n4. Postorder Traversal");
printf("\n5. Search");
printf("\n6. Exit");
printf("\nEnter your choice: ");
scanf("%d", &choice);
switch (choice)
{
case 1:

printf("Enter numeric key: ");
scanf("%d", &value);
root = insert(root, value);
break;
case 2:
if (root == NULL)
printf("Tree is empty!");
else
{
printf("Inorder Traversal: ");
inorder(root);
}
break;
case 3:
if (root == NULL)
printf("Tree is empty!");
else
{
printf("Preorder Traversal: ");
preorder(root);
}
break;
case 4:
if (root == NULL)
printf("Tree is empty!");
else
{
printf("Postorder Traversal: ");
postorder(root);
}
break;
case 5:
printf("Enter key to search: ");
scanf("%d", &value);

result = search(root, value);
if (result != NULL)
printf("Key %d found in the BST!", value);
else
printf("Key %d not found!", value);
break;
case 6:
printf("Exiting program...");
exit(0);
default:
printf("Invalid choice!");
}
}
return 0;
}
