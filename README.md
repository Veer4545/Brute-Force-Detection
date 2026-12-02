# Brute Force Attack Detection Using Splunk

## Project Overview
This project focuses on detecting SSH brute force login attempts using Splunk.

## Domain
SOC (Security Operations Center)

## Tools Used
- Splunk
- Linux

## Log Source
`/var/log/auth.log`

## Splunk Index
`auth_logs`

## Project Objectives
- Monitor Linux SSH authentication logs.
- Identify failed password attempts.
- Search successful password logins.
- Count failed login attempts by host.
- Visualize failed login attempts over time.

## Findings
- Failed login attempts: 20
- Source IP: `10.10.10.4`
- Successful login: 1
- Failed attempts occurred within one 5-minute time bucket.

## Prevention
- Use strong passwords.
- Enable Multi-Factor Authentication (MFA).
- Restrict SSH access.
- Monitor failed login attempts.
- Investigate suspicious login activity.

