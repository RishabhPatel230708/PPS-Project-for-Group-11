
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define FILE_NAME "toll_records.dat"

struct Transaction
{
    char vehicleNumber[20];
    char vehicleType[20];
    char date[15];
    char entryTime[10];
    float tollPaid;
};

struct Transaction *transactions = NULL;
int count = 0;
int capacity = 2;

// Function declarations
float calculateToll(int type, int hour);
char *getVehicleType(int type);
struct Transaction *createTransaction();
void addTransaction();
void searchVehicle();
void searchDate();
void dailyReport();
void displayAll();
void saveToFile();
void loadFromFile();
void freeMemory();

// Calculate toll based on vehicle type and time
float calculateToll(int type, int hour)
{
    float toll;

    switch(type)
    {
        case 1:
            toll = 100;     // Car
            break;

        case 2:
            toll = 250;     // Truck
            break;

        case 3:
            toll = 200;     // Bus
            break;

        case 4:
            toll = 50;      // Bike
            break;

        default:
            return 0;
    }

    // Off-peak discount: 20% between 10 PM and 6 AM
    if(hour >= 22 || hour < 6)
    {
        toll = toll - (toll * 0.20);
    }

    return toll;
}

// Return vehicle type
char *getVehicleType(int type)
{
    switch(type)
    {
        case 1: return "Car";
        case 2: return "Truck";
        case 3: return "Bus";
        case 4: return "Bike";
        default: return "Unknown";
    }
}

// Create a dynamically allocated transaction
struct Transaction *createTransaction()
{
    struct Transaction *newRecord;

    newRecord = (struct Transaction *)malloc(sizeof(struct Transaction));

    if(newRecord == NULL)
    {
        printf("\nMemory allocation failed!\n");
        return NULL;
    }

    return newRecord;
}

// Add new vehicle transaction
void addTransaction()
{
    int type, hour, minute;
    struct Transaction *newRecord;

    if(count == capacity)
    {
        capacity *= 2;

        struct Transaction *temp;

        temp = (struct Transaction *)realloc(
            transactions,
            capacity * sizeof(struct Transaction)
        );

        if(temp == NULL)
        {
            printf("\nMemory expansion failed!\n");
            capacity /= 2;
            return;
        }

        transactions = temp;
    }

    newRecord = createTransaction();

    if(newRecord == NULL)
        return;

    printf("\nEnter Vehicle Number: ");
    scanf("%19s", newRecord->vehicleNumber);

    printf("\nSelect Vehicle Type:\n");
    printf("1. Car\n");
    printf("2. Truck\n");
    printf("3. Bus\n");
    printf("4. Bike\n");
    printf("Enter choice: ");
    scanf("%d", &type);

    if(type < 1 || type > 4)
    {
        printf("\nInvalid vehicle type!\n");
        free(newRecord);
        return;
    }

    printf("\nEnter Date (DD-MM-YYYY): ");
    scanf("%14s", newRecord->date);

    printf("\nEnter Entry Time (24-hour format):\n");
    printf("Hour (0-23): ");
    scanf("%d", &hour);

    printf("Minute (0-59): ");
    scanf("%d", &minute);

    if(hour < 0 || hour > 23 || minute < 0 || minute > 59)
    {
        printf("\nInvalid time!\n");
        free(newRecord);
        return;
    }

    sprintf(newRecord->entryTime, "%02d:%02d", hour, minute);

    strcpy(newRecord->vehicleType, getVehicleType(type));

    newRecord->tollPaid = calculateToll(type, hour);

    transactions[count] = *newRecord;
    count++;

    printf("\n========== TOLL RECEIPT ==========\n");
    printf("Vehicle Number : %s\n", newRecord->vehicleNumber);
    printf("Vehicle Type   : %s\n", newRecord->vehicleType);
    printf("Entry Time     : %s\n", newRecord->entryTime);
    printf("Date           : %s\n", newRecord->date);
    printf("Toll Amount    : Rs. %.2f\n", newRecord->tollPaid);

    if(hour >= 22 || hour < 6)
        printf("Discount       : 20%%\n");
    else
        printf("Discount       : No discount\n");

    printf("==================================\n");

    free(newRecord);

    saveToFile();
}

// Search vehicle by number
void searchVehicle()
{
    char number[20];
    int found = 0;

    printf("\nEnter Vehicle Number to Search: ");
    scanf("%19s", number);

    for(int i = 0; i < count; i++)
    {
        if(strcmp(transactions[i].vehicleNumber, number) == 0)
        {
            printf("\nVehicle Found!\n");
            printf("Vehicle Number: %s\n", transactions[i].vehicleNumber);
            printf("Vehicle Type  : %s\n", transactions[i].vehicleType);
            printf("Date          : %s\n", transactions[i].date);
            printf("Entry Time    : %s\n", transactions[i].entryTime);
            printf("Toll Paid     : Rs. %.2f\n", transactions[i].tollPaid);

            found = 1;
        }
    }

    if(!found)
        printf("\nNo transaction found!\n");
}

// Search transactions by date
void searchDate()
{
    char search[15];
    int found = 0;

    printf("\nEnter Date (DD-MM-YYYY): ");
    scanf("%14s", search);

    for(int i = 0; i < count; i++)
    {
        if(strcmp(transactions[i].date, search) == 0)
        {
            printf("\nVehicle: %s | Type: %s | Time: %s | Toll: Rs. %.2f\n",
                   transactions[i].vehicleNumber,
                   transactions[i].vehicleType,
                   transactions[i].entryTime,
                   transactions[i].tollPaid);

            found = 1;
        }
    }

    if(!found)
        printf("\nNo records found for this date!\n");
}

// Generate daily report
void dailyReport()
{
    char search[15];
    int car = 0, truck = 0, bus = 0, bike = 0;
    float total = 0;

    printf("\nEnter Date (DD-MM-YYYY): ");
    scanf("%14s", search);

    for(int i = 0; i < count; i++)
    {
        if(strcmp(transactions[i].date, search) == 0)
        {
            total += transactions[i].tollPaid;

            if(strcmp(transactions[i].vehicleType, "Car") == 0)
                car++;

            else if(strcmp(transactions[i].vehicleType, "Truck") == 0)
                truck++;

            else if(strcmp(transactions[i].vehicleType, "Bus") == 0)
                bus++;

            else if(strcmp(transactions[i].vehicleType, "Bike") == 0)
                bike++;
        }
    }

    printf("\n========== DAILY REPORT ==========\n");
    printf("Date             : %s\n", search);
    printf("Total Cars       : %d\n", car);
    printf("Total Trucks     : %d\n", truck);
    printf("Total Buses      : %d\n", bus);
    printf("Total Bikes      : %d\n", bike);
    printf("----------------------------------\n");
    printf("Total Vehicles   : %d\n", car + truck + bus + bike);
    printf("Total Collection : Rs. %.2f\n", total);
    printf("==================================\n");
}

// Display all transactions
void displayAll()
{
    if(count == 0)
    {
        printf("\nNo transactions available!\n");
        return;
    }

    printf("\n========== ALL TRANSACTIONS ==========\n");

    for(int i = 0; i < count; i++)
    {
        printf("\nTransaction %d\n", i + 1);
        printf("Vehicle Number: %s\n", transactions[i].vehicleNumber);
        printf("Vehicle Type  : %s\n", transactions[i].vehicleType);
        printf("Date          : %s\n", transactions[i].date);
        printf("Entry Time    : %s\n", transactions[i].entryTime);
        printf("Toll Paid     : Rs. %.2f\n", transactions[i].tollPaid);
    }
}

// Save transactions to file
void saveToFile()
{
    FILE *fp = fopen(FILE_NAME, "wb");

    if(fp == NULL)
    {
        printf("\nUnable to save file!\n");
        return;
    }

    fwrite(&count, sizeof(int), 1, fp);

    fwrite(transactions, sizeof(struct Transaction), count, fp);

    fclose(fp);
}

// Load previous transactions
void loadFromFile()
{
    FILE *fp = fopen(FILE_NAME, "rb");
    int savedCount;

    if(fp == NULL)
        return;

    if(fread(&savedCount, sizeof(int), 1, fp) != 1 ||
       savedCount < 0 ||
       savedCount > 100000)
    {
        fclose(fp);
        return;
    }

    if(savedCount > 0)
    {
        struct Transaction *temp = malloc(
            savedCount * sizeof(struct Transaction)
        );

        if(temp == NULL)
        {
            fclose(fp);
            printf("\nUnable to load records!\n");
            return;
        }

        if(fread(temp, sizeof(struct Transaction), savedCount, fp)
           != (size_t)savedCount)
        {
            free(temp);
            fclose(fp);
            printf("\nInvalid transaction file!\n");
            return;
        }

        transactions = temp;
        count = savedCount;
        capacity = savedCount;
    }

    fclose(fp);

    printf("\nPrevious transactions loaded: %d\n", count);
}

// Free allocated memory
void freeMemory()
{
    free(transactions);
    transactions = NULL;
    count = 0;
    capacity = 0;
}

// Main function
int main()
{
    int choice;

    transactions = malloc(capacity * sizeof(struct Transaction));

    if(transactions == NULL)
    {
        printf("Memory allocation failed!\n");
        return 1;
    }

    loadFromFile();

    do
    {
        printf("\n\n====================================");
        printf("\n AUTOMATED VEHICLE TOLL MANAGEMENT");
        printf("\n====================================");
        printf("\n1. Register Vehicle / Collect Toll");
        printf("\n2. Search Vehicle Transaction");
        printf("\n3. Search Transactions by Date");
        printf("\n4. Generate Daily Report");
        printf("\n5. Display All Transactions");
        printf("\n6. Exit");
        printf("\n====================================");
        printf("\nEnter Your Choice: ");

        if(scanf("%d", &choice) != 1)
        {
            printf("\nInvalid input!\n");
            break;
        }

        switch(choice)
        {
            case 1:
                addTransaction();
                break;

            case 2:
                searchVehicle();
                break;

            case 3:
                searchDate();
                break;

            case 4:
                dailyReport();
                break;

            case 5:
                displayAll();
                break;

            case 6:
                saveToFile();
                printf("\nThank you for using Toll Management System!\n");
                break;

            default:
                printf("\nInvalid choice! Try again.\n");
        }

    } while(choice != 6);

    freeMemory();

    return 0;
}

