# linux file permissions management-
## Overview 
This project demonstrates how linux file permissions can be inspected and modified using standard linux commands. Proper permission management is a fundamental cybersecurity practice because it helps prevent unauthorized access while ensuring authorized users can securely access files and directories. 
This project was completed as part of my hands-on linux security training in the Google Cybersecurity Professional Certificate.
___

## Skills Demonstrated 
- Linux Command Line
- File permission Management
- Access Control
- Principle of Least Privilege
- Linux Security
- Hidden File Management
- directory Permissions

___

## Commands Used 
### Display File Permissions 

```bash
ls -la
```
Displays all files, including hidden files, along with ownership and permission Information. 
___

### Remove write permission from others 
```bash
chmod o-w project_k.txt
```
Removes write access for users outside the owwner and assigned group. 
___

### Modify hidden file permissions 
```bash
chmod u=rw,g=r,o= .project_x.txt 

Sets:
- Owner: Read & Write
- Group: Read
- Others: No Access
___

### Modify directory permission

```bash
chmod g-x drafts
```
Removes execute permission from the group to prevent unauthorized directory access. 
___

## Linux Permission Example 
Example permission string:
```
-rw-rw-r--   
```
Meaning:

| Section   | Permission   |
|-----------|--------------|
| File Type | Regular File |
| Owner     | Read + Write |
| Group     | Read + Write |
| Others    | Read Only    |

___

## Security Concepts 

This project demonstrates 
- Least Privilege
- Acess Control
- File Security
- Directory Security
- Permission Auditing
- Linux Administration

___ 

## What I learned 
During this project i learned how to :
- Inspect Linux permissions
- Interpret permission strings
- Secure files using chmod
- Protect hidden files
- Restrict directory access
- Apply security best practices using Linux

___ 

## Technologies 
- Linux
- Bash
- chmod
- ls
- Terminal

___ 

**Author**

Samuel Awere 
Computer Science Student | Aspiring Cloud Security Engineer | IAM Analyst | Google Cybersecurity Professional 


 
