#include<stdio.h>
int main()
{
int arr1[3]={1,2,3};
int arr2[3]={5,6,7};
int arr3[6];
for (int i=0;i<3;i++){
    arr3[i]=arr1[i];
    arr3[i+3]=arr2[i];
}
for (int i=0;i<6;i++){
 printf("%d",arr3[i]);
}
return 0;
}
