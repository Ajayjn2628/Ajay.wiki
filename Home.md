Linux commands

1. ls - The most frequently used command in Linux to list directories
2. pwd - Print working directory command in Linux
3. cd - Linux command to navigate through directories
4. mkdir - Command used to create directories in Linux
5. mv - Move or rename files in Linux
6. cp - Similar usage as mv but for copying files in Linux
7. rm - Delete files or directories
8. touch - Create blank/empty files
9. ln - Create symbolic links (shortcuts) to other files
10.clear - Clear the terminal display
11. cat - Display file contents on the terminal
12.echo - Print any text that follows the command
13.less - Linux command to display paged outputs in the terminal
14.man - Access manual pages for all Linux commands
15.uname - Linux command to get basic information about the OS
16.whoami - Get the active username
17.tar - Command to extract and compress files in linux
18.tar -cvf aws.tar aws/
19.tar -xvf
20.grep - Search for a string within an output
21.head - Return the specified number of lines from the top
22.tail - Return the specified number of lines from the bottom
23.diff - Find the difference between two files
24.cmp - Allows you to check if two files are identical
25.comm - Combines the functionality of diff and cmp
26.sort - Linux command to sort the content of a file while outputting
27.export - Export environment variables in Linux
28.zip - Zip files in Linux
29.unzip - Unzip files in Linux
30.ssh - Secure Shell command in Linux
31.service - Linux command to start and stop services
32.ps - Display active processes
33.kill and killall - Kill active processes by process ID or name
34.df - Display disk filesystem information

35.mount - Mount file systems in Linux
36.chmod - Command to change file permissions
37.chown - Command for granting ownership of files or folders
38.ifconfig - Display network interfaces and IP addresses
39.traceroute - Trace all the network hops to reach the destination
40.wget - Direct download files from the internet
41.ufw - Firewall command
42.iptables - Base firewall for all other firewall utilities to interface with
43.apt, pacman, yum, rpm - Package managers depending on the distribution
44.sudo - Command to escalate privileges in Linux
45.cal - View a command-line calendar
46.alias - Create custom shortcuts for your regularly used commands
47.dd - Majorly used for creating bootable USB sticks
48.whereis - Locate the binary, source, and manual pages for a command
49.whatis - Find what a command is used for
50.top - View active processes live with their system usage
51.useradd and usermod - Add a new user or change existing user data
52.passwd - Create or update passwords for existing users

1 systemctl It is used to get all information and to manage services in the system.
2 Journalctl It is used to collect log information.
3 dig It is used to get DNS server information.
4 nslookup It is used to get DNS server information.
5 zip/unzip/t
ar

It is used to compress or decompress the file.

6 lsblk It is used to see the block device’s information with their logical partition.
7 curl & wget It is used to transfer data to or from a server, also used in connection-related

troubleshooting.

8 free It Keeps track of memory and displays free and used memory.
9 usermod It is used to add and modify an existing user.
10 kill It is used to terminate a process under a given ID
11 uptime It is used to display for how long the system is running.

12 sed It is a text editor used to perform a different operation on a file.
13 chmod It is used to change file/directory permission.
14 chown It is used to change file/directory ownership.
15 wall It is used to write messages to all users.
16 df & du Both commands are used to see disk space. Df-used to see free and used
space on the mounted system.Du-used to see disk usage for all files and
directories.

17 Ip or
ifconfig

Both work the same to display and manipulate route & network interface.

18 traceroute It is a network troubleshooting utility
19 mount &
umount

1)mount is used to attach (or mount) a filesystem to a specific directory in the
file system hierarchy.2)umount is used to detach (or unmount) a mounted
filesystem from its mount point.

20 fdisk This command is used to see disk space.fdisk is especially used to display disk
partitions, sizes, managing disk and types with the multiple commands under
fdisk.

21 tcpdump tcpdump tool is mostly used by the system administrator for troubleshooting

connectivity-related issues in linux.
22 ping To check connectivity between 2 nodes.
23 netstat To get the network statistic/status information.
24 env To see current environment variables and their associated values.
25 ufw The ufw (uncomplicated firewall) command is used to configure and use the

firewall.

26 awk used for text processing and manipulation.
27 uptime Show system uptime.
28 lscpu Display cpu info

Networking Commands

ifconfig

Display network
interface
information.

ifconfig
shows the details of all network interfaces.

ping

Send ICMP echo
requests to a host.

ping google.com
sends ICMP echo requests to “google.com” to check
connectivity.

netstat

Display network
connections and
statistics.

netstat -tuln
shows all listening TCP and UDP connections.

ss

Display network
socket information.

ss -tuln
shows all listening TCP and UDP connections.

ssh

Securely connect to
a remote server.

ssh user@hostname
initiates an SSH connection to the specified hostname.

scp

Securely copy files
between hosts.

scp file.txt user@hostname:/path/to/destination
securely copies “file.txt” to the specified remote host.

wget

Download files from
the web.

wget http://example.com/file.txt
downloads “file.txt” from the specified URL.

curl

Transfer data to or
from a server.

curl http://example.com/
retrieves the content of a webpage from the specified URL.

*** uniq command
1) Create the file with name Firstnames.txt
antoine
xavier
steven
patrick
xavier
antoine
antoine
Steven
2) $ sort firstnames.txt | uniq
antoine
patrick
steven
Xavier
3) To display only the rows that appear only once, use the -u option:
$ sort firstnames.txt | uniq -u

*** Find command
find /var/log -name "*.log"
*** SED command

sed -n '/ERROR/ p' log.txt
sed 's/ERROR/CRITICAL/' log.txt
awk '/ERROR/{print $0}' log.txt

*** AWK command

awk '{print $1, $2}' log.txt
awk -F "," '{print $1, $2}' log.txt
