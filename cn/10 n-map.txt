#include <stdio.h>
#include <stdlib.h>
int main() {
    char target[100];
    char command[150];
    int choice;
    printf("Enter the target IP address or domain: ");
    scanf("%s", target);
    printf("Choose the type of Nmap scan you want to run:\n");
    printf("1. Quick scan (-T4 -F)\n");
    printf("2. Full scan (no extra options)\n");
    printf("3. Scan for open ports only (-p-)\n");
    printf("4. OS detection (-O)\n");
    printf("5. Aggressive scan (-A)\n");
    printf("Enter your choice (1-5): ");
    scanf("%d", &choice);
    // Construct the Nmap command based on user choice
    switch(choice) {
        case 1:
            sprintf(command, "nmap -T4 -F %s", target);
            break;
        case 2:
            sprintf(command, "nmap %s", target);
            break;
        case 3:
            sprintf(command, "nmap -p- %s", target);
            break;
        case 4:
            sprintf(command, "nmap -O %s", target);
            break;
        case 5:
            sprintf(command, "nmap -A %s", target);
            break;
        default:
            printf("Invalid choice. Exiting.\n");
            return 1; }
    printf("Running the following Nmap command:\n%s\n", command);
    // Execute the Nmap command
    int status = system(command);
    if (status == -1) {
        printf("Failed to execute Nmap command.\n");
        return 1;
    } else {
        printf("Nmap scan completed.\n");
    }
    return 0;}

