### Pointer

int ages = [34, 33, 43, 42];

char *names[] = {"VAN", "CHi", "nguyen"};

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


