### 

struct NAME {

} [VARIABLE_NAME];

```
struct Person {
   char *name;
   int age;
   int height;
   int weight;
};

struct Person *Person_create(char *name, int age, int height, int weight)
{
   struct Person *who = malloc(sizeof(struct Person)); // Khai bao cai me truoc

   // Using assert to check pointer
   assert(who != NULL);

   // Using dot replace the dereference
   *(who).name = strdup(name); // Malloc the name
}

struct Person_destroy(struct Person *who)
{
    assert(who != NULL);

   free(who->name); Free the con truoc
   free(who); // Cai me sau
}
```