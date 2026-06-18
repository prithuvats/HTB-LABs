https://labs.hackthebox.com/achievement/machine/3270766/489




# HTB - Toppers

## Reconnaissance

An Nmap scan identified a web server running on the target machine.

During initial enumeration, a reference to an S3-compatible storage service was discovered, indicating that the application relied on external object storage.

---

## Enumeration

Using the AWS CLI, I connected to the exposed storage service and confirmed access.

Further inspection revealed that bucket listing was enabled and several files were accessible, including application-related files.

This indicated a storage misconfiguration and suggested that user-controlled content might be accepted by the application.

---

## Exploitation

Testing confirmed that files could be uploaded to the storage bucket.

An uploaded PHP file became accessible through the web application and was executed by the server.

This demonstrated that the application trusted and processed files stored in the bucket, resulting in remote code execution.

---

## Post Exploitation

After achieving command execution, a reverse shell connection was established.

With interactive access to the target system, filesystem enumeration was performed and the flag file was located.

The machine was successfully completed.

---

## Attack Chain

Nmap Scan

↓

Discovery of S3-Compatible Storage

↓

Bucket Enumeration

↓

Upload Capability Identified

↓

File Upload Abuse

↓

Remote Code Execution

↓

Reverse Shell

↓

Flag Discovery

---

## Lessons Learned

This machine demonstrated how a storage misconfiguration can become a critical security issue when uploaded files are trusted by a web application.

The most important lesson was that enumeration is often more important than exploitation. The vulnerability was only discovered after identifying the storage service and understanding how it interacted with the application.
