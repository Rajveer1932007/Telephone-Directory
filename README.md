#include<stdio.h>
#include<stdlib.h>
struct creator{
   char crt_name[20];
   int crt_subscriber, crt_videos, crt_mostviews, crt_income;
}crt[20],temp;
int n=0;
int main()
{ int i,j,c,s,flag=0;


while(1)
{
   printf("\n menu\n1.Add record\n2.Display record\n3.Sort\n4.Search\n5.Exit\nEnter your choice:");
   scanf("%d",&c);
   switch(c){
       case 1:
        printf("Enter the number of Creators whose details have to be filled(Max 20): ");
   scanf("%d", &n);
   for(i = 0; i < n; i++) {
       printf("==========================================Creator No.%d===================================\n", i + 1);
       printf("Enter name of the creator: ");
       scanf("%s", crt[i].crt_name);
       printf("Enter the number of subscriber: ");
       scanf("%d", &crt[i].crt_subscriber);
       printf("Enter the number of videos: ");
       scanf("%d", &crt[i].crt_videos);
       printf("Enter number of views on the most viewed video: ");
       scanf("%d", &crt[i].crt_mostviews);
       printf("Enter the annual income of the creator($): ");
       scanf("%d", &crt[i].crt_income);
   }
   break;
   case 2:
   for(i = 0; i < n; i++) {
       printf("=======================================================================================");
       printf("\n%d.Name of the creator: %s\n", i + 1, crt[i].crt_name);
       printf("The number of subscriber: %d\n", crt[i].crt_subscriber);
       printf("The number of videos: %d\n", crt[i].crt_videos);
       printf("Number of views on the most viewed video: %d\n", crt[i].crt_mostviews);
       printf("The annual income of the creator: %d\n", crt[i].crt_income);
   }
break;
case 3:
for(i = 0; i < n - 1; i++) {
       for(j = i + 1; j < n; j++) {
           if(crt[i].crt_subscriber < crt[j].crt_subscriber) {
               temp = crt[i];
               crt[i] = crt[j];
               crt[j] = temp;
           }
       }
   }
   printf("\nSorted the records,use display option to check!");
   break;
   case 4:
   printf("\nEnter Rank of the creator: ");
   scanf("%d",&s);
   for(i=0;i<n;i++)
   {
       if(i+1==s)
       {
         printf("\n%d.Name of the creator: %s", i + 1, crt[i].crt_name);
       printf("\nThe number of subscriber: %d", crt[i].crt_subscriber);
       printf("\nThe number of videos: %d\n", crt[i].crt_videos);
       printf("\nNumber of views on the most viewed video: %d\n", crt[i].crt_mostviews);
       printf("The annual income of the creator: %d\n", crt[i].crt_income);
       flag=1;
       }
      
   }
   if(flag=0){
       printf("\nRecord not found!");
   }
   break;
   case 5:
   exit(0);
   }
}
return 0;
}
