# -Basic-Bash-Administration-Automation
In Linux system administration, automating user account creation helps onboard new employees efficiently. Instead of manually creating each account, a bash script can read usernames from a file, assign default passwords, and create users automatically, ensuring consistency, accuracy, and time efficiency.

Step 1: Prepare the Username List
First, create a text file that contains the usernames you want to add to the system.
Each username should be on its own line.

`nano importantusernames.txt`



Step 2: Write the Bash Automation Script
Next, create a new Bash script that will handle user creation, password assignment, and logging.

`nano bashadmin.sh`


First thing you will do is you will add Shebang once you open the .sh you created

`#!/bin/bash`


In this part of the script, we define three key variables that make the code flexible, organized, and easy to modify later.


<img width="211" height="62" alt="image" src="https://github.com/user-attachments/assets/36d15d33-fe46-4b27-ab91-d9408e916a18" />




`users="importantusernames.txt"`

This variable stores the path to the file that contains all the usernames you want to create.
Each line in that file should contain one username.



<img width="360" height="223" alt="image" src="https://github.com/user-attachments/assets/3a145092-ed79-4d29-bc4f-42d3870c9cb5" />


`log="referenceusers.log"`

This variable defines the log file where the script will record all successfully created user accounts.


`default_pass="Hello123"`

This variable holds the default password assigned to all newly created accounts.
When the script runs, it uses this password to initialize each user’s login credentials:


Loop Through Each Username
This section of the script uses a while loop to go through the username list and process each entry one by one.


<img width="182" height="32" alt="image" src="https://github.com/user-attachments/assets/8c21ed27-84d0-42ef-80de-eebb4d3d8780" />

`while read Partners`

This command starts a loop that reads the importantusernames.txt file line by line.

Each time the loop runs, it reads one username and temporarily stores it in the variable `$Partners.`

Think of it as: “Read the next username from the list and hold it in memory while I work with it.”


<img width="400" height="182" alt="image" src="https://github.com/user-attachments/assets/8b7fc70d-f3a5-40a3-ba7f-d8f4aeea13d3" />

----------------------------------------------------------------------------------------------

Create the User

`sudo useradd -m "$Partners"`


sudo ensures administrative privileges are used.

useradd creates the account.

-m tells Linux to also create a home directory for that user.

----------------------------------------------------------------------------------------------

Set a Default Password

`echo "$Partners:$default_pass" | sudo chpasswd`


This command securely sends the username and default password into chpasswd.

It updates the system’s password database for that new user.

Every new employee gets the same initial password (which they should change later).

----------------------------------------------------------------------------------------------


Log the Result

`echo "$Partners created successfully" >> "$log"`


This line appends a success message into the log file.

The >> operator adds text to the end of the file without overwriting it.

You now have a record of all the accounts created.

----------------------------------------------------------------------------------------------

Print Confirmation

`echo "$Partners has been created."`


Provides visual feedback in the terminal so the admin can see which user is being processed.

This helps confirm the script is running correctly.

----------------------------------------------------------------------------------------------

Close the Loop

`done < "$users"`


This tells the while loop to continue reading from the file importantusernames.txt until it reaches the end.

The < "$users" part redirects the contents of the file into the loop.

----------------------------------------------------------------------------------------------

Make the Script Executable

Before running your script, you must give it execute permission:

`chmod +x bashadmin.sh`

----------------------------------------------------------------------------------------------

When you run:

`sudo bash bashadmin.sh`


Youll see:



<img width="533" height="376" alt="image" src="https://github.com/user-attachments/assets/7aef798b-e7df-42e8-b901-77ad82cd165f" />

----------------------------------------------------------------------------------------------

And in referenceusers.log:


<img width="380" height="176" alt="image" src="https://github.com/user-attachments/assets/1a217d55-5f4c-4ca0-be6d-8deb354db245" />

----------------------------------------------------------------------------------------------

This is a screenshot of my script:
<img width="516" height="406" alt="image" src="https://github.com/user-attachments/assets/1667bac2-a731-470a-a965-fafb71e7f95f" />
