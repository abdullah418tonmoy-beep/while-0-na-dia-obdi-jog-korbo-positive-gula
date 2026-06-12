#include <stdio.h>

int main()
{
    int n,sum=0;

    printf("Enter a positive integer: ");
    scanf("%d", &n);


    while(n!=0) //0 na dia obdi jog korbo
    {
        if(n>0) // sudhu positive tai nibo
        {
        sum+=n;

        }
        scanf("%d", &n);

    }
       printf("%d\n",sum); //print seshe korbo

    return 0;
}
