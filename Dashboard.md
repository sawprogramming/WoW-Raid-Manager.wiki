This page contains information on how to navigate all of the controls located in the main dashboard page of the admin dashboard.

# Record Attendance
By default, the controls to record the raid group's attendance are open. To open them otherwise, click on the calendar icon in the top center of the Admin Dashboard panel.  
![Attendance Recording Dashboard Page](http://i.imgur.com/WwelFn0.png)  
By default, all points are set to Present (1). Click on a different value for any player to change how many they receive. Then, select the date on the bottom of the panel (defaults to whatever day it currently is) and click the "Save" button located at the bottom right of the panel to save the group's attendance for that day. Clicking the red X button on the end of a row in the table will stop that player from being recorded for that day's attendance. Clicking the refresh button at the top right will reset the table to its initial state.

# Disputes
Clicking the exclamation point button in the top center of the Admin Dashboard panel will open the dispute management interface.  
![Admin Dashboard Dispute Interface](http://i.imgur.com/ZGMTV3p.png)  
This table shows all of the unresolved disputes, showing you who disputed which record, how many points they think are correct, and their reason for that. You have two options: approve or reject the dispute.

## Approve a Dispute
To approve a dispute, click on the green check mark button on the row which has the dispute you wish to approve. Doing so will bring up a confirmation modal:  
![Approve Dispute Confirmation Modal](http://i.imgur.com/GR3XK8f.png)  
Clicking on the Approve button on the bottom right of this modal will approve the dispute, changing the points received on that attendance record to whatever the dispute requested.

## Reject a Dispute
To approve a dispute, click on the red X button on the row which has the dispute you wish to reject. Doing so will bring up a confirmation modal:  
![Reject Dispute Confirmation Modal](http://i.imgur.com/Dmbb4L2.png)  
Clicking on the "Reject" button on the bottom right of this modal will reject the dispute and will not alter the corresponding attendance record.

# Admin Functions
Here you can change certain overall application settings.  
![Admin Functions](http://i.imgur.com/6KnGmPa.png)  
Change any of the settings and press the "Save" button located at the bottom right of the panel to save changes.
* Frequency - how often to check for new realms 
* Time - at which time to check for new realms
* Backup - downloads a backup of all of the tables this application needs to run in csv format.
* Restore - restores the database from a valid backup
* Drop Tables on Uninstall - deletes the database if when you uninstall the application if enabled.