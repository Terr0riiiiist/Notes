```c
typedef struct SNode *Stack;
struct SNode{ 
		ElementType Data; 
		struct SNode *Next; 
} ;
```

> 用链表的尾部表示最底端，链表头部表示栈顶
> 每次只需要改一到两个指针，时间复杂度$\large{}O(1){}$
> 头插,头删


#### 创建堆栈
```c
Stack CreateStack(){
	Stack S;
	S = (Stack) malloc(sizeof(struct SNode));
	S->Next = NULL;
	return S; //创建头节点，返回指针
}
```

#### 判断是否为空栈
```c
int IsEmpty(Stack S){
	return (S->Next == NULL);
}
```

![[Excalidraw/Linked Stack|698]]


#### 压入
```c
void Push(ElementType item, Stack S){
	struct SNode *TempCell;
	TempCell = malloc(sizeof(struct SNode));
	TempCell->Data = item;
	TempCell->Next = S->Next;
	S->Next = TempCell;
 }
```

#### 删除
```c
ElementType Pop(Stack S) {
	struct SNode *FirstCell;
	ElementType TopElem;
	if (IsEmpty(S)) {
		printf("Empty Stack!");
		return ERROR;
	} else {
		FirstCell = S->Next;
		S->Next = FirstCell->Next;
		TopElem = FirstCell->Data;
		free(FirstCell);
		return TopElem;
	}
}
```