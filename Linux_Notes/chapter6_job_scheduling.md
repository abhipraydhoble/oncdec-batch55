# ${\color{blue}\textbf{Linux Crontab (Task Scheduling)}}$

## ${\color{red}\textbf{1. What is Crontab?}}$

- Crontab stands for **Cron Table**.
- It is used to automate repetitive tasks at specific times, dates or intervals.
- It allows us to execute Linux commands and scripts automatically without manual intervention.
- Cron is a background service responsible for executing scheduled tasks.
- Each scheduled task is known as a **Cron Job**.


### Real-Time Uses

- Taking daily backups.
- Creating files and directories automatically.
- Cleaning old log files.
- Monitoring server resources.
- Automating repetitive administrative tasks.

---

## ${\color{red}\textbf{2. Crontab Syntax}}$

```text
* * * * * command_to_run
- - - - -
| | | | |
| | | | +---- Day of the week (0 - 6) [Sunday = 0]
| | | +------ Month (1 - 12)
| | +-------- Day of the month (1 - 31)
| +---------- Hour (0 - 23)
+------------ Minute (0 - 59)
```

**Note:** Cron uses the 24-hour time format. In common Linux cron implementations, both 0 and 7 represent Sunday.

---

## ${\color{red}\textbf{3. Special Characters in Crontab}}$

| Character | Description | Example |
|---|---|---|
| `*` | Every possible value | `* * * * *` |
| `,` | Multiple values | `0 6,18 * * *` |
| `-` | Range of values | `0 9-17 * * *` |
| `/` | Step or interval | `*/10 * * * *` |

---

## ${\color{red}\textbf{4. Crontab Commands}}$

### To create or edit cron jobs

```bash
crontab -e
```

This command opens the current user's crontab in a text editor, where we can add, modify or remove cron jobs.

### To view current cron jobs

```bash
crontab -l
```

### To remove all cron jobs

```bash
crontab -r
```

---

## ${\color{red}\textbf{5. Practical Cron Job Examples}}$

### Example 1: Create a file every minute

```bash
* * * * * touch /root/example.txt
```

### Example 2: Create a directory every day at 8:30 AM

```bash
30 8 * * * mkdir -p /tmp/demo
```

### Example 3: Create a file every 5 minutes

```bash
*/5 * * * * touch /tmp/test.txt
```

### Example 4: Create a file on 19th June at 8:30 AM every year

```bash
30 8 19 6 * touch /tmp/example.txt
```

### Example 5: Take a backup of the /etc directory every day at midnight

```bash
0 0 * * * tar -cvzf /backup/etc-backup.tar.gz /etc
```

### Example 6: Take a backup every day at 6 AM and 6 PM

```bash
0 6,18 * * * tar -cvzf /backup/etc-backup.tar.gz /etc
```

### Example 7: Create a directory every Monday at 9 AM

```bash
0 9 * * 1 mkdir -p /tmp/weekly
```

### Example 8: Take a backup every Sunday at midnight

```bash
0 0 * * 0 tar -cvzf /backup/weekly-backup.tar.gz /etc
```

### Example 9: Store the current date and time in a file every minute

```bash
* * * * * date >> /tmp/time.txt
```

### Example 10: Store disk utilization every 10 minutes

```bash
*/10 * * * * df -h >> /tmp/disk-usage.txt
```

**Note:**

- If a file already exists, `touch` updates its timestamps.
- If a directory already exists, `mkdir -p` does not create a duplicate directory.
- The backup destination directory must exist before executing the `tar` command.
- Using the same backup filename will overwrite the previous backup.
- Appropriate permissions are required to back up system directories such as `/etc`.

---

## ${\color{red}\textbf{6. Common Cron Expressions}}$

| Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `*/10 * * * *` | Every 10 minutes |
| `*/30 * * * *` | Every 30 minutes |
| `0 * * * *` | Every hour |
| `0 */6 * * *` | Every 6 hours |
| `0 0 * * *` | Every day at midnight |
| `30 8 * * *` | Every day at 8:30 AM |
| `0 6,18 * * *` | Every day at 6 AM and 6 PM |
| `0 9-17 * * *` | Every hour between 9 AM and 5 PM |
| `0 9 * * 1-5` | Monday to Friday at 9 AM |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 0 1 * *` | First day of every month |
| `0 * 20 7 *` | Every hour on 20th July |
| `0 0 1 1 *` | Every year on 1st January |

---

## ${\color{red}\textbf{7. Crontab Special Keywords}}$

Linux also provides predefined keywords for commonly used schedules.

| Keyword | Description |
|---|---|
| `@reboot` | When the cron service starts, typically at system startup |
| `@hourly` | Every hour |
| `@daily` | Every day at midnight |
| `@weekly` | Every Sunday at midnight |
| `@monthly` | First day of every month |
| `@yearly` | First day of every year |

### Examples

```bash
@reboot touch /tmp/startup.txt
```

```bash
@hourly date >> /tmp/time.txt
```

```bash
@daily tar -cvzf /backup/daily-backup.tar.gz /etc
```

```bash
@weekly mkdir -p /tmp/weekly
```

---

## ${\color{red}\textbf{8. Cron Service Management}}$

The cron service must be running in the background to execute scheduled tasks.

### Ubuntu / Debian

**Check service status:**

```bash
systemctl status cron
```

**Start the service:**

```bash
sudo systemctl start cron
```

**Enable the service at system startup:**

```bash
sudo systemctl enable cron
```

### RHEL / CentOS / Amazon Linux

**Check service status:**

```bash
systemctl status crond
```

**Start the service:**

```bash
sudo systemctl start crond
```

**Enable the service at system startup:**

```bash
sudo systemctl enable crond
```

**Note:** The cron package must be installed on the system.

---

## ${\color{red}\textbf{9. Real-Time Scenario: Automated Daily Backup}}$

Suppose you are working as a Linux Administrator in an IT company.

Your company wants to take a backup of system configuration files every day at midnight.

Instead of taking backups manually every day, we can automate this task using crontab.

### Step 1: Create a backup directory

```bash
sudo mkdir -p /backup
```

### Step 2: Test the backup command manually

```bash
sudo tar -cvzf /backup/etc-backup.tar.gz /etc
```

### Step 3: Open the root user's crontab

```bash
sudo crontab -e
```

### Step 4: Schedule the backup

```bash
0 0 * * * tar -cvzf /backup/etc-backup.tar.gz /etc
```

### Step 5: Verify the cron job

```bash
sudo crontab -l
```

### Step 6: Verify the backup file

```bash
sudo ls -lh /backup
```

Now, cron will automatically take a backup of the `/etc` directory every day at midnight, provided the server and cron service are running.

### To create a separate backup file for each date

```bash
0 0 * * * tar -cvzf /backup/etc-$(date +\%F).tar.gz /etc
```

Example backup files:

```text
etc-2026-12-11.tar.gz
etc-2026-12-12.tar.gz
etc-2026-12-13.tar.gz
```

**Note:** The `%` character must be escaped using `\` when used directly inside a crontab command.

---



---






### Useful Online Tool

[Crontab Guru](https://crontab.guru/) — Used to understand and verify cron expressions.

---
