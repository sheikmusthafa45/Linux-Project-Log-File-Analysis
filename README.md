                                                              Linux Project: Log File Analysis

                                                              
This is my submission for the Linux Log File Analysis project. I worked on analyzing the system logs
inside my Ubuntu VM and followed the commands that were given in the task sheet. Below I am
noting down what I did and what I observed.



1. Failed Login Attempts:
I used the command to search for "Failed password" in the auth.log file.
- File created: failed_logins.txt (last 10 entries)
- File created: failed_login_count.txt (total count)
In my case, the count was 18 failed login attempts.


2. SSH Connection Attempts:
I checked for SSH logins using grep for "ssh" and "Accepted".
- File created: ssh_connections.txt
In my VM there were no accepted SSH connections, so the file came out empty.


3. System Startup Messages:
I tried to grep for systemd startup messages.
- File created: startup_messages.txt
This also came out empty since no startup messages matched in syslog.


4. Disk Related Messages:
I used dmesg to check disk related messages.
- File created: disk_messages.txt
This file contained RAMDISK info, disk quota message, and the SCSI disk attachment message.


5. Summary Report:
I wrote a small summary in log_summary.txt which basically notes down the results from above
steps in short.

6. Packaging:
Finally, I collected all the .txt files into a folder called log_project and then zipped it as
log_project.zip.



Reflection:
The main challenge I faced was remembering the sudo password each time. Also some commands
gave empty files (like ssh_connections and startup_messages), but I verified this is correct because
my VM had no SSH logins and no matching systemd startup logs.
Overall, this project helped me understand how to search and filter logs in Linux, and how to collect
results in files for later submission.
