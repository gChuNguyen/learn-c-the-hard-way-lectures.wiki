### Pointer

* type *ptr A pointer of type named ptr
* *ptr The value of whatever ptr is pointed at
* *(ptr + i). The value of (whatever ptr is pointed at plus i). Type jump depends on the type. char will be 1 int will be 4, 
* &thing The address of thing
* type *ptr = &thing A pointer of type named ptr set to the address of thing
* ptr++ Increment where pre points

***

int ages = [34, 33, 43, 42];

char *names[] = ["VAN", "CHi", "nguyen"];

//Setup array
int *cur_age = ages;
char **cur_name = names; // This is a pointer to character pointers

tại sao *(cur_name + 1) vi [add1, add2, add3, add4]. Kieu char

### Using pointer 

for (int = 0; i < count; i++)
{
    printf("%s is %d years old.\n", *(cur_name + 1), *(cur_age + 1))
}

Ta co: (cur_age + i) = &cur_age[i]

> Tai sao co sự khác nhau giữa các kiểu con trỏ
char *a
int *b
long *c
char **d
char 
Khi nó trỏ đến vùng nhớ nào đó
a++ it will increase 1 bytes 
b++ it will increase 4 bytes
d++ it will increase 8 bytes
