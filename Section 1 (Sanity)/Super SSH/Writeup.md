# TBG — Super SSH

## 📌 Challenge Info
- **Category:** SSH, Shell
- **Difficulty:** Easy
- **Author:** Jeffery John
- **Date:** 2024


## 📝 Description
```
Using a Secure Shell (SSH) is going to be pretty important.
Additional details will be available after launching your challenge instance.

After launching instance:
- Using a Secure Shell (SSH) is going to be pretty important.
- Can you ssh as ctf-player to titan.picoctf.net at port 64131 to get the flag?
- You'll also need the password 84b12bae. If asked, accept the fingerprint with yes.
- If your device doesn't have a shell, you can use: https://webshell.picoctf.org
- If you're not sure what a shell is, check out our Primer: https://primer.picoctf.com/#_the_shell
```


## 📂 Provided Files
- Nothing just use shell

## 🧠 Thought Process

### Step 1 — Start
We've been told that we need to connect to ssh, then open the picoCTF Webshell to connect.

### Step 2 — Connect The SSH
Use this command
```bash
ssh username@server_ip_or_hostname -p port_number
```
Cause the SSH server is listerning on a non-default port (not 22). Then according to description we will type:
```bash
ssh ctf-player@titan.picoctf.net -p 64131
```

If asked, accept the fingerprint with yes.

Then put the password in description, and voila we got the flag.

## 📸 Evidence
![Screenshot](image.png)

## 🚩 Flag
```
picoCTF{s3cur3_c0nn3ct10n_07a987ac}
```


## 📚 References
- [Primer](https://primer.picoctf.com/#_the_shell)

