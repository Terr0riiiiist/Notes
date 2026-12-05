![[Linked Chain . Newhead|712]]

```c
typedef struct Node {
  int data;
  struct Node *next;
} Node;

void insertHead(Node **head, int value) {
  Node *Newnode = malloc(sizeof(Node));
  Newnode->data = value;
  Newnode->next = *head;
  *head = Newnode;
}




```