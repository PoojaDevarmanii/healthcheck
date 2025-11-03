System Date & Time – Current system date and time.

System Uptime – How long the system has been running.

Memory Usage – Total, used, and free memory in megabytes (MB).

CPU Load – Average CPU load for the last 1, 5, and 15 minutes.

Disk Usage – Mounted disk partitions and their usage percentage.

Service Status – Checks if key services (like SSH and Nginx) are running.

Top 5 Memory Consuming Processes – Displays the processes using the most RAM.

1. Setup Log File and Timestamp
LOGFILE="healthlog.txt"
TIMESTAMP=$(date +"%Y-%m-%d %H:%M:%S")

Defines where logs will be stored (healthlog.txt).

Gets the current date and time.

2. Header Section
echo "==================== HEALTH CHECK REPORT ====================" >> $LOGFILE
echo "Timestamp: $TIMESTAMP" >> $LOGFILE


Adds a title and timestamp to the log file.

3. System Date & Time
echo "System Date & Time: $(date)" >> $LOGFILE


Logs the current system date and time.

4. System Uptime
uptime_formatted=$(awk '{print int($1/3600)" hours "int(($1%3600)/60)" minutes"}' /proc/uptime)
echo "System Uptime: $uptime_formatted" >> $LOGFILE


Reads uptime in seconds from /proc/uptime and converts it into hours and minutes.

5. Memory Usage
total_mem=$(grep MemTotal /proc/meminfo | awk '{print $2}')
free_mem=$(grep MemAvailable /proc/meminfo | awk '{print $2}')


Reads total and available memory from /proc/meminfo.

Converts them from KB to MB.

Calculates used memory and logs all values.

6. CPU Load
echo "CPU Load (1, 5, 15 min): $(cut -d ' ' -f 1-3 /proc/loadavg)" >> $LOGFILE


Reads CPU load averages for the past 1, 5, and 15 minutes.

7. Disk Usage
df -h >> $LOGFILE


Displays disk usage of all mounted partitions in human-readable format.

8. Service Status
sc query sshd > /dev/null 2>&1 && echo "SSH: Running " || echo "SSH: Not Running " >> $LOGFILE
sc query nginx > /dev/null 2>&1 && echo "Nginx: Running " || echo "Nginx: Not Running " >> $LOGFILE


Uses sc query to check if sshd and nginx services are running.

Adds the results to the log file.

9. Top 5 Memory-Consuming Processes
wmic process get Name,WorkingSetSize | sort -k2 -n | tail -n 5 >> $LOGFILE


Uses wmic (Windows command) to get running processes and their memory usage.

Sorts by memory size and shows the top 5.