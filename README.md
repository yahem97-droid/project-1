# project-1
experiment1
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
