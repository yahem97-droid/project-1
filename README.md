Section-A (Linked List)
Experiment No.: 1
Program Description: Implementation of Linked List using array.
Solution:
#include <stdio.h>
int main()
{
int data[3] = {10, 20, 30};
int next[3] = {1, 2, -1};
int head = 0;
int i = head;
printf("Linked List: ");

while(i != -1)
{
printf("%d -> ", data[i]);
i = next[i];
}
printf("NULL");
return 0;
}



Experiment No.: 2
Program Description: Implementation of Linked List using Pointers. 
Solution:
#include <stdio.h>
#include <stdlib.h>
struct node
{
int data;
struct node *next;
};

int main()
{
struct node *head, *second, *third;
head = (struct node*)malloc(sizeof(struct node));
second = (struct node*)malloc(sizeof(struct node));
third = (struct node*)malloc(sizeof(struct node));

printf("Enter 3 values:\n");
scanf("%d", &head->data);
scanf("%d", &second->data);
scanf("%d", &third->data);

head->next = second;
second->next = third;
third->next = NULL;

printf("Linked List: ");
printf("%d -> ", head->data);
printf("%d -> ", second->data);
printf("%d -> NULL", third->data);
return 0;
}



Experiment No.: 3
Program Description: Implementation of Doubly Linked List using Pointers
Solution:
#include <stdio.h>
#include <stdlib.h>
struct node
{
int data;
struct node *prev;
struct node *next;
};

int main()
{
struct node *first, *second, *third;

first = (struct node*)malloc(sizeof(struct node));
second = (struct node*)malloc(sizeof(struct node));
third = (struct node*)malloc(sizeof(struct node));

printf("Enter 3 values:\n");
scanf("%d", &first->data);
scanf("%d", &second->data);
scanf("%d", &third->data);

first->prev = NULL;
first->next = second;

second->prev = first;
second->next = third;
third->next = NULL;
third->prev = second;

printf("Doubly Linked List:\n");
printf("NULL <- %d <-> %d <-> %d -> NULL",
first->data, second->data, third->data);
return 0;
}






Section-B (Stack)
Experiment No.: 1
Program Description: Implementation of Stack using Array.
Solution:
#include <stdio.h>
int main()
{
int stack[5];
int top = -1;

top++;
stack[top] = 10;

top++;
stack[top] = 20;

top++;
stack[top] = 30;

printf("Stack elements:\n");
printf("%d\n", stack[top]);
printf("%d\n", stack[top-1]);
printf("%d\n", stack[top-2]);

return 0;
}








Experiment No.: 2
Program Description: Implementation of Stack using Pointers.
Solution:
#include <stdio.h>
#include <stdlib.h>
struct node
{
int data;
struct node *next;
};
int main()
{
struct node *top, *n1, *n2, *n3;

n1 = (struct node*)malloc(sizeof(struct node));
n2 = (struct node*)malloc(sizeof(struct node));
n3 = (struct node*)malloc(sizeof(struct node));

n1->data = 10;
n1->next = NULL;

n2->data = 20;
n2->next = n1;

n3->data = 30;
n3->next = n2;

top = n3;   // top of stack

printf("Stack elements:\n");
printf("%d\n", top->data);
printf("%d\n", top->next->data);
printf("%d\n", top->next->next->data);
return 0;
}








Experiment No.: 3
Program Description: Program for Tower of Hanoi using recursion.
Solution:
#include <stdio.h>
void toh(int n, char from, char to, char aux)
{
if(n == 1)
{
printf("Move disk 1 from %c to %c\n", from, to);
return;
}
toh(n-1, from, aux, to);
printf("Move disk %d from %c to %c\n", n, from, to);
toh(n-1, aux, to, from);
}
int main()
{
int n;
printf("Enter number of disks: ");
scanf("%d", &n);
toh(n, 'A', 'C', 'B');
return 0;
}





Experiment No.: 4
Program Description: Program to find out factorial of given number using recursion. Also show the various states of stack using in this program.
Solution:
#include <stdio.h>
int fact(int n)
{
if(n == 1)
return 1;
else
return n * fact(n - 1);
}
int main()
{
int num;

printf("Enter a number: ");
scanf("%d", &num);
printf("Factorial = %d", fact(num));
return 0;
}





Section-C (Queue)
Experiment No.: 1
Program Description: Implementation of Queue using Array.
Solution:
#include <stdio.h>
int main()
{
int q[5];
int front = -1, rear = -1;

rear++;
q[rear] = 10;
front = 0;

rear++;
q[rear] = 20;

rear++;
q[rear] = 30;

printf("Queue elements:\n");
printf("%d ", q[front]);
printf("%d ", q[front + 1]);
printf("%d ", q[front + 2]);
return 0;
}











Experiment No.: 2
Program Description: Implementation of Queue using Pointers.
Solution:
#include <stdio.h>
#include <stdlib.h>
struct node
{
int data;
struct node *next;
};
int main()
{
struct node *front, *rear, *n1, *n2, *n3;

n1 = (struct node*)malloc(sizeof(struct node));
n2 = (struct node*)malloc(sizeof(struct node));
n3 = (struct node*)malloc(sizeof(struct node));

n1->data = 10;
n1->next = n2;

n2->data = 20;
n2->next = n3;

n3->data = 30;
n3->next = NULL;

front = n1;
rear = n3;
printf("Queue elements:\n");
printf("%d ", front->data);
printf("%d ", front->next->data);
printf("%d ", front->next->next->data);
return 0;
}











Experiment No.: 3
Program Description: Implementation of Circular Queue using Array.
Solution:
#include <stdio.h>
int main()
{
int cq[5];
int front = 0, rear = -1, size = 5;

rear = (rear + 1) % size;
cq[rear] = 10;

rear = (rear + 1) % size;
cq[rear] = 20;

rear = (rear + 1) % size;
cq[rear] = 30;

printf("Circular Queue elements:\n");
printf("%d ", cq[front]);
printf("%d ", cq[(front + 1) % size]);
printf("%d ", cq[(front + 2) % size]);
return 0;
}








Section-D (Trees)
Experiment No.: 1
Program Description: Implementation of Binary Search Tree.
Solution:
#include <stdio.h>
#include <stdlib.h>
struct node
{
int data;
struct node *left;
struct node *right;
};
int main()
{
struct node *root, *n1, *n2, *n3;

root = (struct node*)malloc(sizeof(struct node));
n1   = (struct node*)malloc(sizeof(struct node));
n2   = (struct node*)malloc(sizeof(struct node));
n3   = (struct node*)malloc(sizeof(struct node));

root->data = 20;
root->left = n1;
root->right = n2;

n1->data = 10;
n1->left = NULL;
n1->right = NULL;

n2->data = 30;
n2->left = n3;
n2->right = NULL;

n3->data = 25;
n3->left = NULL;
n3->right = NULL;

printf("Binary Search Tree created successfully\n");

printf("Root node : %d\n", root->data);
printf("Left child of root : %d\n", root->left->data);
printf("Right child of root : %d\n", root->right->data);
printf("Left child of %d : %d\n", root->right->data, root->right->left->data);
return 0;
}










Experiment No.: 2
Program Description: Conversion of BST PreOrder/PostOrder/InOrder.
Solution:
#include <stdio.h>
#include <stdlib.h>
struct node
{
int data;
struct node *left;
struct node *right;
};
void inorder(struct node *root)
{
if(root != NULL)
{
inorder(root->left);
printf("%d ", root->data);
inorder(root->right);
}
}
void preorder(struct node *root)
{
if(root != NULL)
{
printf("%d ", root->data);
preorder(root->left);
preorder(root->right);
}
}
void postorder(struct node *root)
{
if(root != NULL)
{
postorder(root->left);
postorder(root->right);
printf("%d ", root->data);
} }
int main()
{
struct node *root, *l, *r;
root = (struct node*)malloc(sizeof(struct node));
l = (struct node*)malloc(sizeof(struct node));
r = (struct node*)malloc(sizeof(struct node));
root->data = 20;
l->data = 10;
r->data = 30;

root->left = l;
root->right = r;
l->left = l->right = NULL;
r->left = r->right = NULL;

printf("Inorder   : ");
inorder(root);
printf("\nPreorder  : ");
preorder(root);
printf("\nPostorder : ");
postorder(root);
return 0;
}













Section-E (Sorting & Searching)
Experiment No.: 1
Program Description: Implementation of Sorting (any four)
a. Bubble 
b. Selection 
c. Insertion 
d. Quick 
e. Merge
Solution: (A) Bubble Sort
#include <stdio.h>
int main()
{
int a[5] = {5, 1, 4, 2, 3};
int i, j, temp;

for(i = 0; i < 5; i++)
{
for(j = 0; j < 4; j++)
{
if(a[j] > a[j+1])
{
temp = a[j];
a[j] = a[j+1];
a[j+1] = temp;
}
}
}

printf("Sorted array: ");
for(i = 0; i < 5; i++)
printf("%d ", a[i]);
return 0;
}








Solution: (B) Selection Sort
#include <stdio.h>
int main()
{
int a[5] = {64, 25, 12, 22, 11};
int i, j, min, temp;

for(i = 0; i < 4; i++)
{
min = i;
for(j = i+1; j < 5; j++)
if(a[j] < a[min])
min = j;

temp = a[i];
a[i] = a[min];
a[min] = temp;
}

printf("Sorted array: ");
for(i = 0; i < 5; i++)
printf("%d ", a[i]);
return 0;
}










Solution: (C) Insertion Sort
#include <stdio.h>
int main()
{
int a[5] = {9, 5, 1, 4, 3};
int i, key, j;

for(i = 1; i < 5; i++)
{
key = a[i];
j = i - 1;

while(j >= 0 && a[j] > key)
{
a[j+1] = a[j];
j--;
}
a[j+1] = key;
}

printf("Sorted array: ");
for(i = 0; i < 5; i++)
printf("%d ", a[i]);
return 0;
}









Solution: (D) Quick Sort
#include <stdio.h>
void quick(int a[], int low, int high)
{
int i = low, j = high, pivot = a[low], temp;

if(low < high)
{
while(i < j)
{
while(a[i] <= pivot) i++;
while(a[j] > pivot) j--;

if(i < j)
{
temp = a[i];
a[i] = a[j];
a[j] = temp;
}
}

a[low] = a[j];
a[j] = pivot;

quick(a, low, j-1);
quick(a, j+1, high);
}
}

int main()
{
int a[5] = {10, 7, 8, 9, 1};

quick(a, 0, 4);

printf("Sorted array: ");
for(int i = 0; i < 5; i++)
printf("%d ", a[i]);
return 0;
}













Experiment No.: 2
Program Description: Implementation of Binary Search on a list of numbers stored in an Array
Solution:
#include <stdio.h>
int main()
{
int a[5] = {10, 20, 30, 40, 50};
int key, low = 0, high = 4, mid, found = 0;
printf("Enter element to search: ");
scanf("%d", &key);

while(low <= high)
{
mid = (low + high) / 2;
if(a[mid] == key)
{
found = 1;
break;
}
else if(a[mid] < key)
low = mid + 1;
else
high = mid - 1;
}
if(found == 1)
printf("Element found at position %d", mid + 1);
else
printf("Element not found");
return 0;
}










Experiment No.: 3
Program Description: Implementation of Binary Search on a list of strings stored in an Array
Solution:
#include <stdio.h>
#include <string.h>
int main()
{
char a[5][10] = {"apple", "banana", "grapes", "mango", "orange"};
char key[10];
int low = 0, high = 4, mid, found = 0;
printf("Enter string to search: ");
scanf("%s", key);
while(low <= high)
{
mid = (low + high) / 2;
if(strcmp(a[mid], key) == 0)
{
found = 1;
break;
}
else if(strcmp(a[mid], key) < 0)
low = mid + 1;
else
high = mid - 1;
}
if(found)
printf("String found at position %d", mid + 1);
else
printf("String not found");
return 0;
}















Experiment No.: 4
Program Description: Implementation of Linear Search on a list of strings stored in an Array.
Solution:
#include <stdio.h>
#include <string.h>
int main()
{
char a[5][10] = {"apple", "banana", "grapes", "mango", "orange"};
char key[10];
int i, found = 0;

printf("Enter string to search: ");
scanf("%s", key);
for(i = 0; i < 5; i++)
{
if(strcmp(a[i], key) == 0)
{
found = 1;
break;
}
}
if(found)
printf("String found at position %d", i + 1);
else
printf("String not found");
return 0;
}











