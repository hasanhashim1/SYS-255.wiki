1.First we need to go to Group Policy Management
2. Now in the Group Policy Management, we need to Right Click and Select “Create a GPO in this domain, and Link it here”
3. Now we need to name it we can name the new GPO whatever you like, I’ve named mine “Users–Sales Drives
4. Now on the GPO right-click and select Edit to edit it.
5. next we need Navigate to User Configuration -> Preferences -> Windows Settings -> Drive Mappings
6. now Right-Click Drive Mappings, Select New – > Mapped Drive
7. next we need to Configure Drive Mapping Properties
8. in the General Tab Settings
      * In location put the path to the share/folder you want to map a drive to.
      * Select a drive letter
      * Choose Update for action
      * Label as: This is optional but may be beneficial for users.
9. in the Common Tab Settings
      * Select “Run in logged on users’s security context
      * Select Item-level Targeting
      * Click the Targeting Button
10. now Select New Item
 and then Select Organization Unit then select the OU you want to target
11. now we need to Click OK, Click OK again to close the new drive properties
12. finally we all done!
