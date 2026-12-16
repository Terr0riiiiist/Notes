```c
typedef struct SNode *Stack;
struct SNode{ 
		ElementType Data; 
		struct SNode *Next; 
} ;
```

#### 创建堆栈
```c
Stack CreateStack(){
	Stack S;
	S = (Stack) malloc(sizeof(Stack));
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



 }
```