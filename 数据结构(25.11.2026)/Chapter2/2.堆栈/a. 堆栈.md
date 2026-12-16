> **堆栈(Stack) : 具有一定操作约束的线性表
        只在一端做***插入、删除***

插入: ==Push==
出栈: ==🔵Pop==
**后入先出: Last In First Out (LIFO)

堆栈实现:
```c
#define MaxSize <Element Counts>
typedef struct SNode *Stack;
struct SNode{
	ElementType Data[MaxSize];
	int Top;
};
```

### 入栈
```c
void Push(Stack PtrS, ElementType item) {
	if (PtrS->Top == MaxSize - 1) {
		printf("Full Stack!");
		return;
	} else {
		PtrS->Data[++(PtrS->Top)] = item;
		return;
	}
} //将对应的item填入对应的一维数组，并更新数组下标Top
```

### 出栈
```c
#define ERROR -1
ElementType Pop(Stack PtrS){
	if (PtrS->Top == -1){
		printf("Empty Stack!");
		return ERROR;
	} else return (PtrS->Data[(PtrS->Top)--]);
}
```

