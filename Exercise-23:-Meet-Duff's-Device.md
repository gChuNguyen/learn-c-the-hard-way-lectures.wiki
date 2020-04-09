### normal copy

````
int normal_copy(char *from, char *to, int count)
{
    int i = 0;
 
    for(i = 0; i < count; i++)
    {
         to[i] = from[i];
    }

   return i;
}