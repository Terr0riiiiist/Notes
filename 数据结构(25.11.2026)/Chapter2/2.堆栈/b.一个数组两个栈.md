*请用一个数组实现两个堆栈，要求最大地利用数组空间，使数组只要有空间入栈操作就可以成功
使这两个栈分别从数组的两头开始向中间生长；当两个栈的栈顶指针相遇时，表示两个栈都满了*
```c
#define MaxSize <Element Counts>
struct DStack {
	int Top1;
	int Top2;
}
S.Top1 = -1;
S.Top2 = MaxSize;
```
- 为什么要让两个指针指向数组外面：栈顶指针指向的地方代表已有元素，Push的时候**先让指针(数组下标)自增再写入**
	- 往第一个栈写入元素的时候，-1++ = 0;往`DStack[0]`写入元素，指针指向0，表示`DStack[0]`已有元素; 写入第二个栈同理

#### 入栈
```c
void Push (struct DStack *PtrS, ElementType item, int tag){
	// tag=1 :第一个栈 
	if(PtrS->Top2 - PtrS->Top1 == 1){
		printf("Full Stack!");
		return;
	}
	if(tag == 1)
		PtrS->Data[++(PtrS->Top1)] = item;
	else
		PtrS->Data[++(PtrS->Top2)] = item;
}
```

#### 出栈
```c
ElementType Pop( struct DStack *PtrS, int Tag ){
	if (Tag == 1){
		if(PtrS->Top1 == -1){
			printf("Empty Stack!");
			return;
		} else return PtrS->Data[(PtrS->Top1)--];
	else {
		if(PtrS->Top2 == -1){
			printf("Empty Stack!");
			return;
		} else return PtrS->Dta[(PtrS->Top2)++];
	}
}
```