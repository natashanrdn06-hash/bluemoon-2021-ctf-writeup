# Screenshot Evidence

Evidence images are numbered in the order they occurred during the lab. They document discovery, enumeration, the QR clue, FTP retrieval, SSH access, privilege escalation, and flag retrieval.

| Step | Screenshot(s) |
| --- | --- |
| Kali interface and host discovery | [01](01-kali-interface-host-discovery.png) |
| BlueMoon service scan | [02](02-bluemoon-service-scan.png) |
| Web home page and source | [03](03-web-homepage.png), [04](04-web-source.png) |
| Image metadata and file check | [05](05-image-metadata.png), [06](06-image-binwalk.png) |
| Initial web scans | [07](07-gobuster-small-wordlist.png), [08](08-gobuster-extension-scan.png) |
| FTP and SSH service checks | [09](09-ftp-anonymous-check.png), [10](10-ssh-auth-methods.png) |
| Hidden path and QR clue | [11](11-gobuster-hidden-text.png), [12](12-hidden-text-page.png), [13](13-qr-code.png), [14](14-qr-decoded-output.png) |
| FTP access and retrieved files | [15](15-ftp-login.png), [16](16-ftp-files-downloaded.png), [17](17-ftp-note-and-password-list.png), [18](18-robin-password-list.png) |
| Robin SSH access and flag | [19](19-hydra-result.png), [20](20-robin-ssh-and-user-flag.png) |
| Robin to Jerry | [21](21-robin-sudo-permissions.png), [22](22-feedback-script.png), [23](23-jerry-shell-and-docker-group.png), [24](24-jerry-home-and-user-flag.png) |
| Docker image | [25](25-docker-image-command-typo.png), [26](26-docker-alpine-image.png) |
| Root shell and final flag | [27](27-root-shell-and-root-flag.png) |

> The QR decode, password-list, and Hydra screenshots contain lab credentials. This repository is private; review and redact these before making it public.
