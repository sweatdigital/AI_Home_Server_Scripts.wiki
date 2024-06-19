<!DOCTYPE html>

<html>
<head>
	
	
	<title></title>
	<meta name="generator" content="LibreOffice 7.3.7.2 (Linux)"/>
	<style type="text/css">
		body,div,table,thead,tbody,tfoot,tr,th,td,p { font-family:"Liberation Sans"; font-size:x-small }
		a.comment-indicator:hover + comment { background:#ffd; position:absolute; display:block; border:1px solid black; padding:0.5em;  } 
		a.comment-indicator { background:red; display:inline-block; border:1px solid black; width:0.5em; height:0.5em;  } 
		comment { display:none;  } 
	</style>
	
</head>

<body>

Networking |  
-- | --
Command | Description
ping | Sends a packet to a network host to test connectivity. Useful for checking if a server is up and running.
ssh | Securely connects to a remote Linux machine, allowing you to run commands or transfer files.
scp | Copies files securely between two Linux machines using SSH.
telnet | Establishes a connection to a network service (e.g., FTP) for testing purposes.
nc | Opens a network connection to a remote host, allowing you to test port connectivity or transfer files.
dig | Performs DNS lookups and displays information about domain names.
nslookup | Displays information about domain names and their associated IP addresses.
host | Displays information about domain names and their associated IP addresses.
  |  
Process Related
Command | Description
ps | Displays information about running processes, including their process ID and command line.
kill | Terminates a process by sending it a signal. Useful for stopping misbehaving programs.
top | Displays system resource usage and running processes.
htop | Displays detailed information about running processes, including CPU usage and memory consumption.
pmap | Displays the memory map of a process, showing which parts of memory are being used.
lsof | Lists open files for a specific process or user.
pgrep | Searches for a process by name or pattern.
pkill | Kills a process by name or pattern.
  |  
File Commands
Command | Description
cp | Copies files from one location to another.
mv | Moves or renames files.
rm | Deletes files and directories.
mkdir | Creates new directories.
rmdir | Removes empty directories.
touch | Creates a new file with the specified timestamp.
ln | Creates a symbolic link to another file or directory.
chown | Changes the ownership of a file or directory.
  |  
User and Groups
Command | Description
useradd | Adds a new user account.
usermod | Modifies an existing user account.
userdel | Deletes a user account.
groupadd | Adds a new group.
groupmod | Modifies an existing group.
groupdel | Deletes a group.
chgrp | Changes the group ownership of a file or directory.
chgown | Changes the owner of a file or directory.
  |  
Package Installation
Command | Description
apt-get | Installs, updates, or removes packages from the Ubuntu repository.
yum | Installs, updates, or removes packages from the Red Hat Enterprise Linux repository.
pip | Installs Python packages from the Python Package Index (PyPI).
gem | Installs RubyGems packages from the RubyGems repository.
npm | Installs Node.js packages from the npm registry.
apt-cache | Searches for and installs packages from the Ubuntu repository.
yum-repo | Manages package repositories on Red Hat Enterprise Linux systems.
  |  
Hardware Integrations
Command | Description
lspci | Lists information about the system's PCI devices.
lsusb | Displays a list of USB devices connected to the system.
hdparm | Shows detailed information about hard disk performance and settings.
smartctl | Monitors and controls SMART (Self-Monitoring, Analysis and Reporting Technology) drives.
lshw | Lists hardware information about the system's CPU, memory, and other components.
dmidecode | Displays detailed information about the system's DMI (Desktop Management Interface) data.
hwinfo | Displays detailed information about the system's hardware configuration.
  |  
Searching
Command | Description
grep | Searches for specific patterns within files or streams.
find | Finds files based on various criteria, such as name, size, or modification time.
locate | Quickly searches for files by their names.
agrep | Performs a case-insensitive search for a pattern in one or more files.
egrep | Searches for a pattern in one or more files using extended regular expressions.
xargs | Builds and executes command lines based on the output of find or locate commands.
  |  
System Management
Command | Description
uptime | Displays how long the system has been running, including the number of users logged in and the load average.
whoami | Displays the username of the current user.
w | Displays information about currently logged-in users, including their usernames, terminal IDs, and CPU usage.
last | Displays a list of previously logged-in users, along with the time they logged in and out.
users | Lists all currently logged-in users.
finger | Displays detailed information about each user, including their username, real name, and email address.
ps | Displays a list of running processes, including their process IDs, usernames, and CPU usage.
kill | Sends a signal to terminate a running process.
reboot | Reboots the system immediately.
  |  
Directory Navigation
Command | Description
cd | Changes the current directory to the specified path.
pwd | Displays the current working directory.
ls | Lists files and directories in the current directory, with optional options for filtering or sorting.
mkdir | Creates a new directory with the specified name.
rmdir | Removes an empty directory.
rm | Deletes files and directories.
cp | Copies files and directories to a new location.
mv | Moves or renames files and directories.
  |  
File Permissions
Command | Description
chmod | Changes the permissions of a file or directory.
chown | Changes the ownership of a file or directory.
umask | Sets the default permissions for newly created files and directories.
getfacl | Displays the access control list (ACL) for a file or directory.
setfacl | Sets the ACL for a file or directory.
chgrp | Changes the group ownership of a file or directory.
chmodgo | Changes the permissions for the owner, group, and others.
  |  
SSH Login
Command | Description
ssh | Establishes a secure connection to a remote Linux machine, allowing you to run commands or transfer files.
scp | Copies files securely between two Linux machines using SSH.
sftp | Allows for secure file transfers between two Linux machines using SSH.
ssh-keygen | Generates a new SSH key pair for authentication.
ssh-copy-id | Copies the public SSH key to a remote machine's authorized_keys file.
  |  
Variables
Command | Description
export | Sets an environment variable that can be used by shell scripts or other programs.
unset | Unsets an environment variable, removing it from the current shell session.
printenv | Displays the values of all environment variables.
set | Sets a shell variable to a specific value.
unset | Unsets a shell variable, removing it from the current shell session.
  |  
File Transfer
Command | Description
cp | Copies files and directories to a new location.
mv | Moves or renames files and directories.
rm | Deletes files and directories.
tar | Creates an archive of files and directories.
gzip | Compresses files using the gzip algorithm.
gunzip | Decompresses files compressed with gzip.
  |  
Disk Usage
Command | Description
df | Displays disk usage statistics for each mounted file system.
du | Displays disk usage statistics for a specific directory or file.
lsblk | Displays information about the block devices on the system.
mount | Mounts a file system to a specific mount point.
umount | Unmounts a file system from its current mount point.
  |  
Shell Commands
Command | Description
echo | Prints text to the console or redirects output to a file.
cat | Displays the contents of a file or concatenates multiple files together.
head | Displays the first few lines of a file, often used for quick previewing.
tail | Displays the last few lines of a file, often used for reviewing log files.
grep | Searches for specific patterns within one or more files.
sed | Edits text streams by performing search-and-replace operations.
  |  
Shortcut Keys
Command | Description
Ctrl+C | Interrupts the current command or process.
Ctrl+Z | Suspends the current command or process.
Ctrl+D | Ends the current command or process.
Tab | Completes a partially typed file name or directory path.
Shift+Delete | Deletes the selected text in the terminal.
F1-F12 | Switches between multiple terminals or windows.


</body>

</html>
