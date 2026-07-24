# Hack The Box - Machienes - Easy - Remote



## What service runs on port 2049?

- Answer: mountd

## Before we proceed enumerating other services, nmap reveals that anonymous login is allowed for FTP. How many files are available over anonymous FTP?

- Answer: 0

## On TCP port 80 we can see a web store. What is the name of the content management system (CMS) present on Remote?

- Answer: umbraco

## Since FTP yielded no results we shift our attention over to NFS shares. What is the name of the directory that is available on NFS? (Don't include a leading /)

- Answer: site_backups

## After mounting the "site_backups" share we realize that an "Umbraco" directory exists inside it. Local installation files sometimes include sensitive information like passwords, usernames, e-mails, etc. What is the name of the file that includes the password for the "admin" user?

- Answer: Umbraco.sdf

## No clear-text passwords were available on that file. But, we managed to grab some password hashes. What is the clear text password of the "admin" user?

- Admin Hash: b8be16afba8c314ad33d812f22a04991b90e2aaa

- Username: admin@htb.local

- Answer: baconandcheese

## USER FLAG

- Answer: 1df7ff8aac2172a9b32f74cf0b01c4d1

## After getting code execution on the system through a vulnerability in Umbraco, what non-default service is running on the system?

- Answer: TeamViewer7

## Which 2019 CVE is related to this version of TeamViewer?

- Answer: CVE-2019-18988

## What is the password that is extracted by exploiting the TeamViewer vulnerability?

- Answer: !R3m0te!

## ROOT FLAG

- Answer: 0015f0e1936b7317cfb5d2e1097e102c