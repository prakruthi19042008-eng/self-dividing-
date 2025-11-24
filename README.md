#include<stdio.h>
int main()
{
    int n,key,flag;
    printf("Enter the value of array:");
    scanf("%d",&n);
    printf("Enter the key:");
    int arr[n];
    for(int i=0;i<=n-1;i++)
    {
        scanf("%d",&arr[i]);
        if(arr[i]==key)
        {
            flag=1;
            break;
        }
    }
    if(flag==0)
    printf("key is not found\n");
    else
    printf("key is found\n");
}


Enter the value of array:5
Enter the key:10
20
100
30
key is found
