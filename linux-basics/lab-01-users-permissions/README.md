# Lab 01 — Users, Groups, Permissions, Auth Logs

## Goal
Practice Linux access control using users/groups, enforce least privilege on a protected directory, and validate activity in authentication logs.

## Environment
- Ubuntu Server VM
- SSH enabled
- Primary user: analyst

## Steps Performed

### Users created
- analyst1
- intern1

Commands:
- sudo adduser analyst1
- sudo adduser intern1

### Group created
- security

Commands:
- sudo groupadd security
- sudo usermod -aG security analyst1

Verification:
- getent group security

### Protected directory
Created and restricted access to a sensitive folder.

Commands:
- sudo mkdir /secure-data
- sudo chown root:security /secure-data
- sudo chmod 770 /secure-data
- ls -ld /secure-data

### Access tests
- intern1: denied (expected)
- analyst1: allowed (expected)

Commands:
- su - intern1
- cd /secure-data
- exit
- su - analyst1
- cd /secure-data
- exit

### Log evidence
Reviewed authentication logs for session activity.

Commands:
- sudo tail -n 20 /var/log/auth.log

## Key Takeaways
- Ownership + group membership controls access.
- chmod 770 grants full access to owner/group and blocks everyone else.
- auth.log records session activity that defenders can review.
