# Brute Force Attack Detection Using Splunk

## Project Overview
This project focuses on detecting SSH brute force login attempts using Splunk by analyzing Linux authentication logs.

## Project Details
- **Domain:** Cybersecurity / SOC
- **Tool:** Splunk
- **Log Source:** `/var/log/auth.log`
- **Index Name:** `auth_logs`

## Objectives
- Monitor Linux SSH authentication logs.
- Identify failed password attempts.
- Search successful password logins.
- Count failed login attempts by host.
- Visualize failed login attempts over time.

## Methodology
1. Collect Linux SSH authentication logs.
2. Ingest logs into Splunk.
3. Search for failed and successful login attempts.
4. Analyze login attempts by source IP and host.
5. Create dashboard panels to visualize login activity.

## Findings
- **Failed Login Attempts:** 20
- **Source IP:** 10.10.10.4
- **Successful Login:** 1
- Failed attempts appeared in one 5-minute time interval.

## Prevention
- Use strong passwords.
- Enable Multi-Factor Authentication (MFA).
- Restrict SSH access.
- Monitor failed login attempts.
- Investigate suspicious login activity.

## Conclusion
This project demonstrates how Splunk can be used to monitor SSH authentication logs, identify suspicious login activity, and visualize potential brute force attempts.
