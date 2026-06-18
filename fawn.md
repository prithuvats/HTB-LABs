Here is a clean **Markdown report file** for your Fawn machine.

You can copy-paste directly into a `.md` file.

---

````md
# Fawn - HTB Writeup

## Objective
The goal of this machine was to identify an exposed service, gain access using default/anonymous authentication, and retrieve the flag.

---

## Reconnaissance

A network scan was performed using Nmap to identify open ports and services.

### Command used:
```bash
nmap -sS -sV -O <target-ip>
````

### Results:

* Port 21/tcp was open
* Service detected: FTP

This indicated that an FTP service was running on the target system.

---

## Initial Access

An FTP client was used to connect to the service.

### Command used:

```bash
ftp -4 <target-ip>
```

The `-4` flag ensured IPv4 connectivity.

---

## Authentication

Anonymous login was attempted and successfully granted access.

### Credentials used:

```text
Username: anonymous
Password: (empty)
```

This indicates the FTP service allowed anonymous access.

---

## Enumeration

After login, directory contents were listed.

### Command used:

```bash
ls
```

A file containing the flag was identified.

---

## Exploitation / Data Extraction

The flag file was downloaded from the server.

### Command used:

```bash
get flag.txt
```

The file was then opened locally to retrieve the flag.

---

## Conclusion

The machine demonstrated:

* Basic network service identification
* FTP enumeration
* Anonymous authentication exploitation
* File retrieval using FTP client

This machine reinforced fundamental service enumeration and default configuration exploitation concepts.

```

---

If you want, I can next:
- :contentReference[oaicite:0]{index=0}
- or :contentReference[oaicite:1]{index=1}
```
