#include <stdio.h> 
#include <stdlib.h> 

#define MIN(x, y) ((x > y) ? y : x)   // Added parentheses around macro

int main() 
{ 
    int orate, drop = 0, cap, x, count = 0, inp[10] = {0}, i = 0, nsec, ch; 

    printf("\nEnter Bucket Size: "); 
    scanf("%d", &cap); 

    printf("\nEnter Output Rate: "); 
    scanf("%d", &orate); 

    do 
    { 
        printf("\nEnter number of packets coming at second %d: ", i + 1); 
        scanf("%d", &inp[i]); 
        i++; 
        printf("\nEnter 1 to continue or 0 to quit: "); 
        scanf("%d", &ch); 
    } 
    while (ch); 

    nsec = i; 

    printf("\nSecond\tReceived\tSent\tDropped\tRemained\n"); 

    for (i = 0; count || i < nsec; i++) 
    { 
        printf("%d", i + 1); 
        printf("\t%d\t", inp[i]); 
        printf("\t%d\t", MIN((inp[i] + count), orate)); 

        if ((x = inp[i] + count - orate) > 0) 
        { 
            if (x > cap) 
            { 
                count = cap; 
                drop = x - cap; 
            } 
            else 
            { 
                count = x; 
                drop = 0; 
            } 
        } 
        else 
        { 
            drop = 0; 
            count = 0; 
        } 

        printf("\t%d\t%d\n", drop, count); 
    } 

    return 0; 
}

