# define-a-symbolic-constant-for-the-value-of-Pi-and-calculate-the-area-of-a-circle.

#include <stdio.h>
#define pi 3.14
int main()
{
  float radius,area;
  printf("enter radius");
  scanf("%f" , &radius);
  
  area=pi*radius*radius;
  
  printf("area %f", area);
  
}
