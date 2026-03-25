```
void *
```
Any pointer can be converted to this.
This can be converted to other types (explicitly if in Cpp)
printf("%p")
Used to represent pointer to smth / location of memory / ...

---

### malloc and memory
> How to create an array with size determined at runtime?

**introducing, dynamic memory**
malloc(size) (in `stdlib.h`) -> void* (starting addr or null)
> Stack memory and heap memory, will be discussed later
```C++
T *p = malloc(N*sizeof(T)); (in Cpp, you need explicit conversion)
for (int i=0; i<=n; i++){
    p[i] = ... (array = pointer)
}
...

free(p) // No GC, memory leak if not free()
```