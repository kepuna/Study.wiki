`NSDictionary`是使用`NSMapTable`实现的，采用拉链法解决哈希冲突。（`NSHashTable`，`NSSet`，`NSMapTable`的实现都是基于拉链法解决哈希冲突）

```objc
// 该结构体描述了遍历一个NSMapTable时的一个指针对象
// 其中包含table对象自身的指针，计数值，和节点指针
typedef struct {
     NSMapTable        *table;
     NSInteger          i;
     struct _NSMapNode *j;
} NSMapEnumerator;

// 该结构体中存放的是几个函数指针
// 用于计算key的哈希地址，判断key是否相等，retain，release操作
typedef struct {
   NSUInteger (*hash)(NSMapTable *table,const void *);
   BOOL (*isEqual)(NSMapTable *table,const void *,const void *);
   void (*retain)(NSMapTable *table,const void *);
   void (*release)(NSMapTable *table,void *);
   NSString  *(*describe)(NSMapTable *table,const void *);
   const void *notAKeyMarker;
} NSMapTableKeyCallBacks;

// 该结构体中存放的三个函数指针
// 定义在对NSMapTable插入一对key－value时，对value对象的操作
typedef struct {
   void       (*retain)(NSMapTable *table,const void *);
   void       (*release)(NSMapTable *table,void *);
   NSString  *(*describe)(NSMapTable *table, const void *);
} NSMapTableValueCallBacks;

@interface NSMapTable : NSObject {
   NSMapTableKeyCallBacks   *keyCallBacks;
   NSMapTableValueCallBacks *valueCallBacks;
   NSUInteger             count;
   NSUInteger             nBuckets;
   struct _NSMapNode  **buckets;
}
```
可以看出来NSMapTable是一个哈希＋链表的数据结构，因此在NSMapTable中插入或者删除一对对象时，
寻找的时间是O（1）＋O（m），m最坏时可能为n。

O（1）：为对key进行hash得到bucket的位置
O（m）：遍历该bucket后面冲突的value，通过链表连接起来。

因此NSDictionary中的Key-Value遍历时是无序的，至如按照什么样的顺序，跟hash函数相关。NSMapTable使用NSObject的哈希函数。
```objc
- (NSUInteger)hash {
   return (NSUInteger)self>>4;
}
```
上述是NSObject的哈希值的计算方式，简单通过移位实现。右移4位，左边补0。因为对象大多存于堆中，地址相差4位应该很正常。