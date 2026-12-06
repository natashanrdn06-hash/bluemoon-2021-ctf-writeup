# BlueMoon:2021 — Lab 2 Report

**Name:** [Your name]
**Student ID:** [Your student ID]

## Executive summary

This report records my authorized BlueMoon:2021 assessment from initial host discovery through verified root access. I followed a staged process: enumerate the lab network, inspect exposed services, follow the web and QR clue to FTP, validate Robin's SSH access, use the permitted sudo script to become Jerry, and use Docker access to reach root. The root shell was verified with id, and I read the final flag from /root/root.txt.

## Objective

The assigned objective was a complete boot-to-root assessment: identify the target, document the access path, retrieve the user flags, escalate privileges, and prove root access. Success requires a root shell with UID 0, not just finding a possible vulnerability.

## Scope and lab environment

This walkthrough documents the authorized BlueMoon:2021 boot-to-root lab in VirtualBox. Kali (`192.168.56.101`) was the tester and BlueMoon (`192.168.56.103`) was the target on the host-only lab network. Kali also used a temporary NAT adapter to install the QR decoder; BlueMoon stayed on the host-only network.

The goal was to discover the target, enumerate its services, gain a user shell, demonstrate privilege escalation, and record the flags. Keep this activity inside the isolated lab.

## Methodology

**Method followed:** host discovery → service enumeration → web-content discovery → credential recovery through FTP → SSH user access → sudo escalation to Jerry → Docker-based escalation to root. Each phase uses the prior phase's finding to justify the next action.

## Step-by-step results

### Step 1 — Discover the target

On Kali, identify its lab interface and address:

```bash
ip -br -4 addr
```

Kali was `192.168.56.101/24` on `eth1`. Discover live hosts on that subnet:

```bash
sudo nmap -sn 192.168.56.101/24
```

Nmap interpreted the `/24` address as the `192.168.56.0/24` subnet and identified BlueMoon at `192.168.56.103`.

**Evidence 01 — Kali interface and host discovery.** The interface output shows Kali at 192.168.56.101/24, and the subnet scan identifies the live lab hosts. This establishes the tester address and target network before service probing.

![Evidence 01: Kali interface and host discovery](evidence/01-kali-interface-host-discovery.png)


### Step 2 — Enumerate services

Scan the two candidate hosts and identify BlueMoon by its HTTP title:

```bash
sudo nmap -sC -sV -oN bluemoon-candidates.txt 192.168.56.100 192.168.56.103
```

BlueMoon's scan showed:

- `21/tcp`: FTP, vsftpd 3.0.3
- `22/tcp`: SSH, OpenSSH 7.9p1
- `80/tcp`: HTTP, Apache 2.4.38 (Debian); page title `BlueMoon:2021`

**Evidence 02 — BlueMoon service scan.** The version scan identifies FTP, SSH, and HTTP on the target and its BlueMoon:2021 page title, which distinguishes it from the other live host.

![Evidence 02: BlueMoon service scan](evidence/02-bluemoon-service-scan.png)


The FTP anonymous check did not report anonymous access:

```bash
sudo nmap -p 21 --script ftp-anon 192.168.56.103
```

**Evidence 09 — FTP anonymous check.** Port 21 is open, but the scan does not show anonymous login succeeding. I therefore continue by looking for credentials disclosed elsewhere on the target.

![Evidence 09: FTP anonymous check](evidence/09-ftp-anonymous-check.png)


SSH advertised password and public-key authentication:

```bash
sudo nmap -p 22 --script ssh-auth-methods 192.168.56.103
```

**Evidence 10 — SSH authentication methods.** SSH accepts password and public-key authentication. This confirms password login is a possible path once a valid lab account credential is found.

![Evidence 10: SSH authentication methods](evidence/10-ssh-auth-methods.png)


### Step 3 — Inspect the website and find hidden content

The home page displayed a maintenance message.

**Evidence 03 — Web homepage.** The browser shows the target's default page and confirms HTTP is reachable at 192.168.56.103.

![Evidence 03: Web homepage](evidence/03-web-homepage.png)
 Its source referenced .starts.jpeg; checking the image and metadata did not reveal an extra clue.

**Evidence 04 — Web source.** The HTML source exposes the .starts.jpeg path, giving a concrete file to inspect before directory enumeration.

![Evidence 04: Web source](evidence/04-web-source.png)

**Evidence 05 — Image metadata.** The metadata output records the downloaded JPEG's properties; it shows no additional clue in the displayed metadata.

![Evidence 05: Image metadata](evidence/05-image-metadata.png)


**Evidence 06 — Image file check.** The binwalk result identifies ordinary JPEG data and no embedded payload, so this image did not provide the next path.

![Evidence 06: Image file check](evidence/06-image-binwalk.png)


A small Gobuster wordlist did not find a useful page.

**Evidence 07 — Initial directory scan.** The small common wordlist returns the web server's default and restricted paths but no new useful page. That result motivates broadening the wordlist.

![Evidence 07: Initial directory scan](evidence/07-gobuster-small-wordlist.png)


**Evidence 08 — Extension scan.** The extension-based scan is dominated by 403 responses and still does not reveal the intended content, so the next pass uses a larger directory list.

![Evidence 08: Extension scan](evidence/08-gobuster-extension-scan.png)
 A larger wordlist found `/hidden_text`:

```bash
gobuster dir -u http://192.168.56.103/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt -t 5 --timeout 20s
```

**Evidence 11 — Hidden path discovery.** The larger wordlist returns /hidden_text with HTTP 200, showing a directory omitted from the home page.

![Evidence 11: Hidden path discovery](evidence/11-gobuster-hidden-text.png)


The `/hidden_text` page contained a “Thank You” link to the QR image `/.QR_C0d3.png`.

**Evidence 12 — Hidden page.** The page displays a maintenance notice and a thank-you link; inspecting the link reveals the QR image used in the next step.

![Evidence 12: Hidden page](evidence/12-hidden-text-page.png)


**Evidence 13 — QR image.** This is the QR image linked by the hidden page. It is downloaded for local decoding rather than executed or opened as a shell instruction.

![Evidence 13: QR image](evidence/13-qr-code.png)


Download and decode it locally:

```bash
wget -O ~/qr.png http://192.168.56.103/.QR_C0d3.png
zbarimg ~/qr.png
```

The QR code revealed FTP credentials for the lab.

**Evidence 14 — Decoded QR output.** The decoder prints the FTP host and username/password variables. The embedded FTP command is treated as data; the credential values are entered manually.

![Evidence 14: Decoded QR output](evidence/14-qr-decoded-output.png)


### Step 4 — Follow the QR clue and retrieve FTP files

Connect to BlueMoon and log in with the QR-provided lab account:

```bash
ftp 192.168.56.103
```

At the `ftp>` prompt:

```text
ls
get information.txt
get p_lists.txt
bye
```

The directory listing contained `information.txt` and `p_lists.txt`.

**Evidence 15 — FTP login.** The FTP banner and successful login confirm access with the QR-provided lab account.

![Evidence 15: FTP login](evidence/15-ftp-login.png)


**Evidence 16 — FTP file retrieval.** The listing and transfer output show that information.txt and p_lists.txt were retrieved from the target.

![Evidence 16: FTP file retrieval](evidence/16-ftp-files-downloaded.png)


**Evidence 17 — FTP note and password list.** The note explains that Robin's password is weak and points to a supplied list, which provides a justified next test against SSH.

![Evidence 17: FTP note and password list](evidence/17-ftp-note-and-password-list.png)


**Evidence 18 — Password list contents.** This screenshot shows the candidate passwords obtained from the target. The list is used only against the authorized BlueMoon SSH service.

![Evidence 18: Password list contents](evidence/18-robin-password-list.png)
 The note addressed Robin and explained that the password list was intended for that account.

### Step 5 — Obtain Robin's SSH shell

The lab-provided list was used only against BlueMoon's SSH service:

```bash
hydra -l robin -P p_lists.txt -t 4 -f ssh://192.168.56.103
```

Hydra found a valid password for `robin`.

**Evidence 19 — Hydra result.** Hydra reports a valid password for the Robin account on BlueMoon SSH. This is the evidence for the credential discovery, not a guess about the account.

![Evidence 19: Hydra result](evidence/19-hydra-result.png)
 I connected over SSH:

```bash
ssh robin@192.168.56.103
```

Verified the account:

```bash
whoami
id
```

The output identified the user as `robin` (UID 1000). In `/home/robin`, `user1.txt` contained the first flag: `Fl4g{u5er1r34ch3d5ucc355fully}`.

**Evidence 20 — Robin shell and first flag.** The SSH session identifies the account as Robin, and reading user1.txt confirms user-level access by returning the first flag.

![Evidence 20: Robin shell and first flag](evidence/20-robin-ssh-and-user-flag.png)


### Step 6 — Escalate from Robin to Jerry

Check Robin's allowed sudo commands:

```bash
sudo -l
```

The output allowed Robin to run `/home/robin/project/feedback.sh` as `jerry` without a password.

**Evidence 21 — Sudo permission.** The sudo listing shows the exact permitted command and target account, establishing the authorized privilege-escalation route.

![Evidence 21: Sudo permission](evidence/21-robin-sudo-permissions.png)
 Reading the script showed it executes the value entered as feedback:

```bash
cd /home/robin/project
cat feedback.sh
```

The relevant unsafe line was:

```bash
$feedback 2>/dev/null
```

**Evidence 22 — Feedback script.** The script executes the supplied feedback variable as a command. Running it through the allowed sudo rule with /bin/bash therefore produces a Jerry shell.

![Evidence 22: Feedback script](evidence/22-feedback-script.png)


Run the script as Jerry and enter `/bin/bash` at the feedback prompt:

```bash
sudo -u jerry /home/robin/project/feedback.sh
```

Verify the resulting account:

```bash
whoami
id
```

The shell ran as `jerry` (UID 1002). `id` showed membership in the `docker` group.

**Evidence 23 — Jerry shell and Docker group.** whoami and id confirm the shell is Jerry and that the account belongs to the docker group, indicating the next privilege boundary to investigate.

![Evidence 23: Jerry shell and Docker group](evidence/23-jerry-shell-and-docker-group.png)
 To document how the second flag was found, list home directories and inspect Jerry's home:

```bash
ls /home
cd /home/jerry
pwd
ls -la
cat user2.txt
```

**Evidence 24 — Jerry home and second flag.** The commands show how I navigated from the home directory listing to Jerry's home and read user2.txt.

![Evidence 24: Jerry home and user flag](evidence/24-jerry-home-and-user-flag.png)

### Step 7 — Obtain and verify root access

Docker was installed and the `alpine:latest` image was available:




```bash
docker images
```

**Evidence 25 — Docker command correction.** This capture records an initial command typo while checking images. Correcting the command to docker images avoids confusing a syntax error with a missing Docker installation.

![Evidence 25: Docker command correction](evidence/25-docker-image-command-typo.png)

**Evidence 26 — Available Alpine image.** The corrected image listing confirms alpine:latest is present and can be used for the controlled container-based escalation.

![Evidence 26: Available Alpine image](evidence/26-docker-alpine-image.png)


Because Jerry belonged to the Docker group, the Docker daemon could be used to mount BlueMoon's root filesystem inside a container. For this lab, the mount was read-only:

```bash
docker run --rm -it -v /:/mnt:ro alpine chroot /mnt /bin/sh
```

Verify root and read the final flag:

```bash
id
cd /root
pwd
ls -la
cat root.txt
```

The id output showed uid=0(root). I read /root/root.txt, which returned the final root flag and completed the required root objective.

**Evidence 27 — Root shell and final flag.** The container shell's identity output shows uid=0(root), and reading /root/root.txt displays the root flag. This confirms the compulsory root objective was completed, not merely attempted.

![Evidence 27: Root shell and final flag](evidence/27-root-shell-and-root-flag.png)


## Findings and defensive lessons

- **Weak SSH password:** Robin's password appeared in a supplied password list. Use unique, long passwords; disable password authentication where practical; and apply rate limits or MFA.
- **Unsafe privileged script:** Robin could run a script as Jerry, and the script executed untrusted feedback as a shell command. Never evaluate user input as a command; validate input and avoid shell evaluation.
- **Docker group grants root-equivalent access:** A user able to control the Docker daemon can mount the host filesystem. Treat Docker access as privileged administrative access and restrict group membership.
- **Information exposure:** The web path and QR code disclosed FTP access; FTP then exposed a user note and password list. Avoid publishing secrets in web assets or unauthenticated file shares; prefer encrypted file-transfer protocols and least privilege.

## Evidence index

Screenshots are embedded beside the procedures and findings they support above. The [evidence index](evidence/README.md) groups the source images by step.

Before publishing publicly, review screenshots for passwords, flags, account names, and any unrelated personal information. These credentials and flags belong to the lab machine; do not reuse them elsewhere.






