# Tj Queue 

## Background 
Currently, many of our extension sends notifications instantly which could create a problem while processing bulk notifications. Also, there is no log to identify whether the notification is processed. 

Each Extension should handle bulk activity and maintain logs of each activity.

## Solution
This extension will provide facility to queue data and process queue as per priority.
Data will be deleted from the queue once it's executed successfully and the log will be stored log file.
![Job Queue](https://user-images.githubusercontent.com/15344223/54255141-d565f180-457c-11e9-88f5-e0ea440ac786.png)
