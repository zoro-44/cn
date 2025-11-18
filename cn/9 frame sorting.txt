#include <stdio.h>
#include <stdlib.h>

// Define a structure for a Frame
typedef struct Frame {
    int seq_num;       // Sequence number of the frame
    char data[100];    // Data of the frame
} Frame;

// Function to sort frames based on their sequence number
void sort_frames(Frame frames[], int n) {
    int i, j;
    Frame temp;
    for (i = 0; i < n - 1; i++) {
        for (j = i + 1; j < n; j++) {
            if (frames[i].seq_num > frames[j].seq_num) {
                // Swap frames[i] and frames[j]
                temp = frames[i];
                frames[i] = frames[j];
                frames[j] = temp;
            }
        }
    }
}

int main() {
    int n, i;

    printf("Enter the number of frames: ");
    scanf("%d", &n);

    // Allocate memory for the frames
    Frame *frames = (Frame *)malloc(n * sizeof(Frame));
    if (frames == NULL) {
        printf("Memory allocation failed.\n");
        return 1;
    }

    // Input frames
    for (i = 0; i < n; i++) {
        printf("Enter sequence number and data for frame %d: ", i + 1);
        scanf("%d %99s", &frames[i].seq_num, frames[i].data);  // safer input
    }

    // Sort the frames by sequence number
    sort_frames(frames, n);

    // Print sorted frames
    printf("\nFrames after sorting by sequence number:\n");
    printf("Seq Num\tData\n");
    for (i = 0; i < n; i++) {
        printf("%d\t%s\n", frames[i].seq_num, frames[i].data);
    }

    // Free the allocated memory
    free(frames);

    return 0;
}

