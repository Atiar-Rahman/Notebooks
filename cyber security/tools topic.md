# **🛡️ Cyber Security-এর Free Tools: কোন Tool কী কাজে লাগে?**

Cyber Security-তে অনেক Free ও Open-source Tool আছে। নিচে গুরুত্বপূর্ণ টুলগুলোকে কাজ অনুযায়ী ভাগ করে দিলাম। প্রতিটির কাজ, ব্যবহার এবং ছোট উদাহরণ দেওয়া হলো।

**নোট:** কিছু টুল সম্পূর্ণ Free, কিছু টুলের Free Edition আছে। এগুলো নিজের ডিভাইস, Lab অথবা অনুমোদিত সিস্টেমে ব্যবহার করবেন।

## **১. Network Security Tools**

Network পরীক্ষা, IP শনাক্ত, Port Scan ও Network Traffic বিশ্লেষণ।

[Kali Linux: Unleashing the Power of Cyber Security | by Cyber Tsunami | Medium](https://images.openai.com/static-rsc-4/R3fypSS8gxjfnSK9WcBxgzToE8rI2wBIlYnWgqRRQBqRYjKQ7U3RuWhluqU2CgFnc5wCpbpzhXgz1HJG1e0PA3IYKGUlhLTWD4vmuDNJctVWsc7No2Vdg3GWIoDXnR6ya6EEWreqOltRo0glvY4RwYL-h_prQGR6SbDK1zPwsVw?purpose=inline)

**1. Nmap**

Free / Open-source

কাজ: Network ও Open Port Scan করা।

উদাহরণ:

```
nmap 192.168.1.10
```

নিজের Lab-এর ডিভাইসে কোন Port খোলা আছে দেখবেন।

[Official website](https://nmap.org/?utm_source=chatgpt.com)

[Wireshark](https://images.openai.com/static-rsc-4/KOwdrh7jgSW1Ma8NdkzwOprPfxXWBTz1zTc5MhY9SdHfgb70x3_5C_uIv9dF5PzFU1X_ulZQo4UZm1MujmFLE7ngHUG0o3RL_xxIdU50qDLcpyT2DD9Bi7R0DjFMkFCqxLvW2xS7w0m25kjm9cub2XYNReTyd4yskgNCg4Sijcc?purpose=inline)

**2. Wireshark**

Free / Open-source

কাজ: Network Packet Capture ও Analysis।

উদাহরণ: আপনার কম্পিউটার থেকে কোন Server-এ Network Traffic যাচ্ছে তা দেখা।

[Official website](https://www.wireshark.org/?utm_source=chatgpt.com)

[Netcat Functionality in network security auditing and troubleshooting! | by Safiullah Khan | Medium](https://images.openai.com/static-rsc-4/6v3k6Oh-CE8M36r-WSVnY84m9LjAfcEu9PxVl77CEND5fJnJOi3dJ2gEuv8EL2cq1jZP4TpXqzdfguer9HhOYLrdY1p6EGn6K395H_fe2RQfIcLliFPXG63yYMBooJFIoRa4o5M6KLyYJ4cX1bKmX9PmzVMPJ6n_trecKhbjVpw?purpose=inline)

**3. Netcat**

Free

কাজ: TCP/UDP Connection পরীক্ষা করা।

উদাহরণ:

```
nc -vz 127.0.0.1 80
```

নিজের কম্পিউটারে Port 80-এ Connection পরীক্ষা।

[在 Linux 上安裝 Angry IP Scanner | Flathub](https://images.openai.com/static-rsc-4/OYrHX3VBACAIERijCsZcec-1vjOs3e5zX75vhwiSHPr7qc2Iq_I9p8dhigP8c3zI7DJpBkFLiRv2TOBiZNPkioHFYO4isOtq0wYdg51ogvgTCIZLMbr9LdcZe6MMLmtKXK0Im2LDXLgTqiebmEvqoni7JmMyjgU-4vtjo_CUwV4?purpose=inline)

**4. Angry IP Scanner**

Free / Open-source

কাজ: Local Network-এ IP Address খুঁজে বের করা।

উদাহরণ: নিজের Home Lab-এর Active Devices শনাক্ত করা।

[Official website](https://angryip.org/?utm_source=chatgpt.com)

## **২. Ethical Hacking ও Penetration Testing Tools**

অনুমোদিত Security Testing ও Vulnerability Assessment।

[Como o Burp Suite pode levar seu pentest para o próximo nível](https://images.openai.com/static-rsc-4/EAyPQf6ad9Rnv3xo9a1XNqT4VmmXvmXDCC4GZKw9YXvtTTzI5wtxdC_wxY5borR2V-fZ391gFiszakUqtKKEpvbCJYPASzPDxpMOr2R6RAQiB8ABvP-VbG7qF4gz8FtvkgiMfuNnPj9Oe8n15RgEPVsOKztI1EprihdZrJ84bng?purpose=inline)

**5. Burp Suite Community Edition**

Free Edition

কাজ: Website Request ও Response পরীক্ষা করা।

উদাহরণ: নিজের Test Website-এর Login Request বিশ্লেষণ।

[Download](https://portswigger.net/burp/communitydownload?utm_source=chatgpt.com)

[File:OWASP ZAP logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/3Lt-Gs86DR-wfrCgGkj7eOALVCXSWng2_hGDgJtM5S-8t1-9-q3mr8sX2wqFUiKq6bdaTiWMy82uH4hd9qHt0Lo29ZzjLG-l-v7eSJHcYz2e90MpK1itTX3Qpud6lMwmxSE5NlPm06yqO5ReoqpleuVjA2bU7gRNmbsXemi7tQQ?purpose=inline)

**6. OWASP ZAP**

Free / Open-source

কাজ: Website-এর Security Vulnerability পরীক্ষা করা।

উদাহরণ: নিজের Demo Website-এ Security Misconfiguration খোঁজা।

[Official website](https://www.zaproxy.org/?utm_source=chatgpt.com)

[Cheat sheet de Metasploit 2.0 | Ethergroup](https://images.openai.com/static-rsc-4/Alg-8peJrcldfHZb6wDYimMTVCIw5tIVnronRHKCl--QNQTcIZRF9PhZDRf-COJqAUjAO4gTxpEH0Unt_HlMCWvrLaV60u-wiBMfA-s6lRNpbTD5uLnrwHr2BPUJwTfXQ3FD788s0i3okuwIZRp81E1Vc-iZhPiJt87fD4GQPWM?purpose=inline)

**7. Metasploit Framework**

Free Framework

কাজ: অনুমোদিত Lab-এ Exploit Testing ও Validation।

উদাহরণ: Vulnerable Virtual Machine-এ Security Testing।

[Official website](https://www.metasploit.com/?utm_source=chatgpt.com)

[Nikto : l’outil open-source pour tester les serveurs web](https://images.openai.com/static-rsc-4/z_Cby3Anh_QNeXoJEw_bHNsJ3PxUMYvBYBmOnO2qZL45ZYv8yaas3weEKYKpHOH9GylqlaCUcKkvgK7r5Q6fHj2Q9VLq32_6yh1HPRmzOErbFQ-6P0gmzypU_J72bg7yHqJO_Zsxy3uXbq3GxDu00ejwEgloTZpfVuS5EuQoJWc?purpose=inline)

**8. Nikto**

Free / Open-source

কাজ: Web Server-এর সাধারণ Security সমস্যা খোঁজা।

উদাহরণ: নিজের Test Server-এর পুরোনো Server Software শনাক্ত করা।

[GitHub](https://github.com/sullo/nikto?utm_source=chatgpt.com)

[Directory Busting with GoBuster. The point of directory busting is… | by Dan Covic | Medium](https://images.openai.com/static-rsc-4/tezROOKkAoz6OGxP0kI7B50_7Wgks2HRHXH7V6j258ou8dTL1zutPeN5hu43iH7jojVyg6STW_F5GPzzHcmn3DDzA02lFJgf1CDCXaz4Rolmi6xAAPWnWv_zNJX1936j4xlyT3_LJkg3jxOWp8u9jL7KlA9Vr_nS7g5WotCufMo?purpose=inline)

**9. Gobuster**

Free / Open-source

কাজ: Website-এর Directory ও DNS Enumeration।

উদাহরণ: নিজের Lab Website-এ লুকানো Test Directory খোঁজা।

[GitHub](https://github.com/OJ/gobuster?utm_source=chatgpt.com)

## **৩. Password Security Tools**

Password Strength, Hashing ও Password Audit।

[magnumripper (magnum) · GitHub](https://images.openai.com/static-rsc-4/8cstmPHO7USTrmhxgCInn-zbeoLcSalQV1hac1ih73HpfE3Vl4662YhsNUfB1AibHEc_bz7joLeSsO8I4A9Jz1Y_ke0MgVdjbM-Tji1CrpqMb9hZDW_R4kQmKdPH9DaTqEcdv_mizYBjiX1XDkGHM3l2hPVpNK86y51-wSp7TMw?purpose=inline)

**10. John the Ripper**

Free / Open-source

কাজ: Password Hash-এর শক্তি পরীক্ষা ও Audit।

উদাহরণ: নিজের Test Hash দুর্বল কিনা পরীক্ষা করা।

[Official website](https://www.openwall.com/john/?utm_source=chatgpt.com)

[ملف:Hashcat logo.png - SalamaTech Wiki سلامتك ويكي](https://images.openai.com/static-rsc-4/FvAMVAAFeDPLsQTTfCPIg8Nn3e1dmn-xSIo5WBuaG33QwnFfj7RRSDlyVyFHQ8SJpYg_b2bacqmHh02k_0Awnj6_DklgVXGhFTO_eVHUfQzmUFRCxWHQgbABRDYZfUv4YPRDiMzmxVcrjTLubVCtKk5zbV6M1O3qZxw4Q9n0TYg?purpose=inline)

**11. Hashcat**

Free / Open-source

কাজ: Password Hash Recovery ও Audit।

উদাহরণ: নিজের তৈরি Hash-এর Password Strength পরীক্ষা।

[Official website](https://hashcat.net/hashcat/?utm_source=chatgpt.com)

[File:KeePassXC.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/lgDYXFKvvAclR9mrLKQeDy4T5O6KM6yPMq6WBdqi5SLiKxk7OSWn0beUjXIUWGmKm0RckzKrjBafT-K4L5DprnlbljOtT8JrkP8kEmA6RljoaYaCaHWXvkKgeVXQDBadnxWlrEnhSj_MZZvQ9Cm7U2YXobPaeZdpNzj7ySPFycM?purpose=inline)

**12. KeePassXC**

Free / Open-source

কাজ: Password নিরাপদে সংরক্ষণ করা।

উদাহরণ: Gmail, Facebook ও অন্যান্য Account-এর Password নিরাপদ Vault-এ রাখা।

[Official website](https://keepassxc.org/?utm_source=chatgpt.com)

## **৪. Vulnerability Scanning Tools**

[OpenVAS Pricing & Reviews 2026 | Techjockey.com](https://images.openai.com/static-rsc-4/yTYgM1A5FO71h1XdFvsz1EKY8-eRZ3zmRS1KaUOaRvqsONMbEpo2TC4IRWFnntlnxxhsVomTB4v_6xeZB4QTMsR41UuAZN0oTducqyStAN7oXpH9HwnuKBKkAgwbzRS9nw8qH6Ca7c1rqMxkUyMHP2hwE6x0c9CgcAFDTiw-vpc?purpose=inline)

**13. OpenVAS / Greenbone**

Community Edition

কাজ: Network ও System Vulnerability Scan।

উদাহরণ: নিজের Lab Server-এ দুর্বলতা খুঁজে বের করা।

[Official website](https://www.greenbone.net/en/community-edition/?utm_source=chatgpt.com)

[Top 10 Open-Source Kubernetes Security Tools Every DevOps Engineer Needs in 2025 | by Baivab Mukhopadhyay | devdotcom | Medium](https://images.openai.com/static-rsc-4/UOg0-8RHJ4MTblX-465wxHhBmRqh2Yds6W2NA1Y0UK5KY34mmo5JwKnU4t6gQmMlMLPllZQFl5iVpM7iyAFTDi07Ks_dEEmLqglvNSfMp1_l9cuW1GEPvmzy7cnbHcUXSgdpkWlO8Gbi4M4k4f5XcK4m1H3pN_fnKGy4pT_APzo?purpose=inline)

**14. Trivy**

Free / Open-source

কাজ: Container, Dependency ও Configuration-এর Vulnerability Scan।

উদাহরণ:

```
trivy image nginx:latest
```

Docker Image-এর Security সমস্যা পরীক্ষা।

[Official website](https://trivy.dev/?utm_source=chatgpt.com)

[Lynis audit reports | Netdata](https://images.openai.com/static-rsc-4/ROBjJZpHzhwj_wozFnPFumlogqDV0vD4_LZYtPHqzmr9blp6wu_wbE9r2-fgjYqB5HUhG4CfHbnEsc_QETe8mw8n-oXXOEV2LPa9PsvBIoCBAiTbMYFNbBejCncllylwQoI3XHCyY-UYfG9MnyitIZIZXZxuZFnMnIp8JP8PDyg?purpose=inline)

**15. Lynis**

Free / Open-source

কাজ: Linux System Security Audit।

উদাহরণ: নিজের Linux Computer-এর Security Configuration পরীক্ষা।

[Official website](https://cisofy.com/lynis/?utm_source=chatgpt.com)

## **৫. Digital Forensics ও Malware Analysis Tools**

[Search: autopsy Logo PNG Vectors Free Download](https://images.openai.com/static-rsc-4/OmR8t0ra0NdAMYU41CLdiZgHEaMT8N5iwLb8dk_GFHqfLwdxlr9Y5K6qp-nv6FljEvsOSfkeOVqW4Xd7KiAu1Rc-_oQi8EeH_MJG5_QpVBNXM_dR2n_Rnt8CtA5U1iBz-Fei6gJTd7dJ2IcRGue1a5bVAH3BtGH3fyH2U7CDkrM?purpose=inline)

**16. Autopsy**

Free / Open-source

কাজ: Digital Forensics ও Disk Investigation।

উদাহরণ: অনুমোদিত Disk Image থেকে Deleted File খোঁজা।

[Official website](https://www.autopsy.com/?utm_source=chatgpt.com)

[Volatility Guide](https://images.openai.com/static-rsc-4/eMr1ZlOZ-xkWlSLl4Pj5-vgQEsUnNMFGrpNyQOn6ofxIscNRWE9Hxu2uUnaRFFU0vBM3THi25FimYpCMGD3HXT95egHqNhgHFoaqdqbd3-AwWfnrthU3vjK8bj5-rAbfUJ3Jg4F27brZ4jqd1aLSHlJFH2MhbE1k1OBx8gIgzgQ?purpose=inline)

**17. Volatility**

Free / Open-source

কাজ: RAM Memory Forensics।

উদাহরণ: Memory Dump থেকে চলমান Process বিশ্লেষণ।

[Official website](https://volatilityfoundation.org/?utm_source=chatgpt.com)

[Regles Yara - Seguridad y alta disponibilidad](https://images.openai.com/static-rsc-4/LpanKg6WlMeX3mydyE0VZ0u4aab9ie2OeWvSpIo4Wti9qvgwSFLVYui6rzlZxp7vtUGvU8UEeyEhP_ah7HfOqMObzbWWntJO-Vo6xmTNcnTkTFIgqOyyHmE9P2NApPN7vd9Ilf5kmptJ0g8vh2q8u6VroSe6k8DjY6GTUqVVM4U?purpose=inline)

**18. YARA**

Free / Open-source

কাজ: Malware-এর Pattern ও Signature শনাক্ত করা।

উদাহরণ: নির্দিষ্ট Malware Pattern মিলে কি না পরীক্ষা।

[Official website](https://virustotal.github.io/yara/?utm_source=chatgpt.com)

[Ghidra -- the Software Reverse Engineering Tool You’ve Been Waiting for -- is Here! > National Security Agency/Central Security Service > Article](https://images.openai.com/static-rsc-4/nkMxHvSgLNzjQgfWaOcI-0ECaLBDjpiPk79bjGPAS7lw92HbcKJBj3qCMnfl44yqJ4VpdCHBBwN3p59W78LB8i_hmHrXCuScDolZdJVN-mAEEzHrJXj35DFdMi744bJUWCpUDuXpdVfy9fP_NfALbQHsdsMWPhHruNkL3JvxCXE?purpose=inline)

**19. Ghidra**

Free / Open-source

কাজ: Reverse Engineering ও Binary Analysis।

উদাহরণ: একটি Sample Program-এর ভিতরের Code বিশ্লেষণ।

[Official website](https://ghidra-sre.org/?utm_source=chatgpt.com)

[10 Best Virustotal  Alternatives & Competitors in 2025](https://images.openai.com/static-rsc-4/_7kR05sf83vsh8zw-wki_-DczUB6AO3o94_rXobanTzo7MHNPOyu8nHD-SRE-RGjVt4kUDcEaqe-0TwM8rG03vCkBZjhFFjhUpa71hkD3kpf-5tyHmMoEVHfAQkAIrxbzmoEyFmhcCk3oAz__5ms_7MaGjekRO1cPYK77SVJ-vU?purpose=inline)

**20. VirusTotal**

Free Online Service

কাজ: File ও URL-এর Malware Reputation পরীক্ষা।

উদাহরণ: সন্দেহজনক File-এর Hash দিয়ে পরিচিত Antivirus Detection দেখা।

[Official website](https://www.virustotal.com/?utm_source=chatgpt.com)

## **৬. Security Monitoring ও System Protection Tools**

[Bringing AI to Wazuh SIEM: How MCP Server Enables Natural Language Security Queries | by Syed Jawad | Medium](https://images.openai.com/static-rsc-4/xdQubFACgv6mAhIiYpHysp9vrTI1O0ToiatuMRMilDrs8NbMndx1w03VN35pUBhthkuMphzBWoWZbc1NyleY93en_6Gk4Rk7vrM5ajJOdzR7MzT8NsKVg9do-kWXpSags1PnGxVvq-DLDuFw1WKw92hWUY9xSGN0IEfQ3HYk9BE?purpose=inline)

**21. Wazuh**

Free / Open-source

কাজ: Security Monitoring, Log Analysis ও Threat Detection।

উদাহরণ: নিজের Computer-এ সন্দেহজনক Login Activity শনাক্ত করা।

[Official website](https://wazuh.com/?utm_source=chatgpt.com)

[Snort Logo PNG Vector (CDR) Free Download](https://images.openai.com/static-rsc-4/W_WvUbgQSSCVmpVHPGKek7pescgI5-qeGblKKW4ME-mnv0CUsqGqVSnNfPv1vQ2YPkCO1PPv4fUGYGx-qBN0QwfQutKgMopH_i_tDadICxgihcw2h8GiRfoOsxMxOjw1z5P2NpX7QIU2NRF1Rwh7nThZGOdGA4Nk3nulo4x_uMA?purpose=inline)

**22. Snort**

Free / Open-source

কাজ: Intrusion Detection ও Network Traffic Monitoring।

উদাহরণ: Network-এ সন্দেহজনক Traffic শনাক্ত করা।

[Official website](https://www.snort.org/?utm_source=chatgpt.com)

[Suricata Installation and IDS/IPS Mode Configuration on Ubuntu | by Hacızadə Fidan | Medium](https://images.openai.com/static-rsc-4/VgFdmD-E06en00W_CcMH7_N10uhXj5fhTObTf-jUnawjYg5YBKU1dUcACEkwdTUu7l6O05JRWmid-YTdSLKxt5XLxL8IzFRmVwCRINQsmbYXsVXLoQiVKt1V5iM2fXQkeIQROMPSCP9HrvuBjr2u5BqjnfEk5gJy16Had3YHAaQ?purpose=inline)

**23. Suricata**

Free / Open-source

কাজ: IDS, IPS ও Network Threat Detection।

উদাহরণ: Network Traffic-এর মধ্যে পরিচিত Attack Pattern খুঁজে পাওয়া।

[Official website](https://suricata.io/?utm_source=chatgpt.com)

[ClamAV Antivirus preços, funcionalidades \[revisão completa\]](https://images.openai.com/static-rsc-4/9EHo9zCiz9LMMrmSyAgHtJr_kkOvIndHSS6bMolbXdQ1XCbotmVST2qxLShLzrLH2ayxVWReQcR7oGP5T7ZVmI1sQY5CjzS6m6rFG089jWY3K9Nq0ntKajrEM7GeH82X50lc8cq94yHd_i3zzLrCbNN0d_pVWLG9-fsNSfJNlqU?purpose=inline)

**24. ClamAV**

Free / Open-source

কাজ: Antivirus Scanning।

উদাহরণ:

```
clamscan -r ~/Downloads
```

নিজের Downloads Folder Scan করা।

[Official website](https://www.clamav.net/?utm_source=chatgpt.com)

## **৭. OSINT ও Information Gathering Tools**

Public Information সংগ্রহ ও Digital Footprint বিশ্লেষণ।

[GitHub - laramies/theHarvester: E-mails, subdomains and names Harvester - OSINT · GitHub](https://images.openai.com/static-rsc-4/pmFSakJmcV9VSFX_bSTiXxIjtuVVXz0wQ8sglRbEzepFEVcsh-QL_KXZqrNJJylWZUwADSPucDgg6qHwO3IMjmE0SDTMe_5auG2sOgYexOVpKfuDBnweXVGyked28cbP2vzzMrirMWEa_ToEibKEX5fYlkian8ZsxtrM3Rp8a3U?purpose=inline)

**25. theHarvester**

Free / Open-source

কাজ: Public Source থেকে Domain সম্পর্কিত Email ও Subdomain Information সংগ্রহ।

উদাহরণ: নিজের Domain-এর Public Footprint খোঁজা।

[GitHub](https://github.com/laramies/theHarvester?utm_source=chatgpt.com)

[Finding Social Media Accounts with Sherlock Python Script](https://images.openai.com/static-rsc-4/jL-c8fSXBg7JmC4TvSPVMo9UmXGwVwij9OENEG_D4Gnni1o6Wetbq80XgKeyPI532N45D5UgmKg1MXhvZQULVJFb3YZolsyQj-yWJpeSM2Fydd_DEBgO2brMGPilP12Efoymal2dkQvxZe3zgXF8POPfrFidVULGdM1WJjETgdQ?purpose=inline)

**26. Sherlock**

Free / Open-source

কাজ: বিভিন্ন Public Website-এ Username-এর উপস্থিতি খোঁজা।

উদাহরণ: নিজের Username কোথায় ব্যবহার হয়েছে দেখা।

[GitHub](https://github.com/sherlock-project/sherlock?utm_source=chatgpt.com)

[GitHub - owasp-amass/amass: In-depth attack surface mapping and asset discovery · GitHub](https://images.openai.com/static-rsc-4/QUg7wGmRaOOarF1Fhnq5Nl0l0z_hhyb8BWhgzUd5jG-36i7MxGhtmzp99CebM-L9DuTFR8IM40NbbMMUWTy4YkY3WPnrYzteCYUZQkJfnjPaLF9o-nRUgnHV0sZnkdFmiPeqzcWPkzarmYhTTGttniBV0TGuiHFcT0XPUA1K9Ik?purpose=inline)

**27. OWASP Amass**

Free / Open-source

কাজ: Attack Surface Mapping ও Domain Enumeration।

উদাহরণ: নিজের Domain-এর Subdomain Inventory তৈরি।

[GitHub](https://github.com/owasp-amass/amass?utm_source=chatgpt.com)

[ExifTool Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/x6jExE0Z3rMs1yxhzwawoG695NNIrUtFUhxca7aFyRbykybnAYk1Sj4C50oMjIKdPYaixiSg2JgkIdSSUu7kG1HXClD68wkAq-c1N-Jtzq6gAexOhwycjie9w7fwtlEWMVAf_XnXHPNDskZu0R-ke54DstgxP-NkKTa2EqzBTm0?purpose=inline)

**28. ExifTool**

Free / Open-source

কাজ: Image ও File-এর Metadata পরীক্ষা।

উদাহরণ:

```
exiftool photo.jpg
```

নিজের ছবির Metadata দেখা।

[Official website](https://exiftool.org/?utm_source=chatgpt.com)

## **৮. Privacy ও Encryption Tools**

[VeraCrypt](https://images.openai.com/static-rsc-4/dXrQcxwE1UhoxH7O2qUVUGteINbENageizjMU8X2rtnTBLLA1vWQEX1bQRGZiozSyoPrRDncxuUa51DPKsPfzv1UT2bu4e8zBh4SGOwri_ycn1VJRJufAOjlAVkNNtOQivsJY8ptidicBeM2nS0j3yxr56RT0PGYEtSffCubXgQ?purpose=inline)

**29. VeraCrypt**

Free / Open-source

কাজ: File Container ও Drive Encryption।

উদাহরণ: ব্যক্তিগত File রাখার জন্য Encrypted Container তৈরি।

[Official website](https://veracrypt.fr/?utm_source=chatgpt.com)

[如何在 Linux 中使用 GPG 加密和解密文件？-腾讯云开发者社区-腾讯云](https://images.openai.com/static-rsc-4/TAQRFsb72XIs94PwLD7oUoVUd34u7YHPsyfoBIxhxRPFYbIcBcPlinhHFVtLWatcDUPlxLH_5Pam_zxKFi1N5oEqopi2ZI5waWZSE5935bhFF_E_4TUD1fLqU_5-eTL0H6gxJHRinKxzS6meJRugtMT_j4tsJnyce9QUrJy5ojo?purpose=inline)

**30. GnuPG (GPG)**

Free / Open-source

কাজ: File ও Email Encryption এবং Digital Signature।

উদাহরণ: নিজের একটি File Encrypt করে রাখা।

[Official website](https://gnupg.org/?utm_source=chatgpt.com)

## **৯. কোন কাজের জন্য কোন Tool?**

এটি আপনার জন্য একটি Quick Reference:

| আপনার কাজ                  | Tool                    |
| -------------------------- | ----------------------- |
| IP ও Port Scan             | Nmap                    |
| Network Traffic দেখা       | Wireshark               |
| Website Testing            | Burp Suite              |
| Website Vulnerability Scan | OWASP ZAP               |
| Ethical Hacking Lab        | Metasploit              |
| Password Audit             | John / Hashcat          |
| Linux Security Audit       | Lynis                   |
| Malware Scan               | ClamAV                  |
| Malware Analysis           | Ghidra / YARA           |
| Digital Forensics          | Autopsy                 |
| RAM Analysis               | Volatility              |
| Security Monitoring        | Wazuh                   |
| Network Attack Detection   | Snort / Suricata        |
| OSINT                      | Sherlock / theHarvester |
| Domain Mapping             | Amass                   |
| File Encryption            | VeraCrypt / GPG         |

## **১০. Beginner হিসেবে প্রথমে কোন ১০টি Tool শিখবেন?**

আমার পরামর্শ, এই ক্রমে শিখুন:

Recommended learning order

1. Nmap
2. Wireshark
3. Linux / Kali Linux
4. Burp Suite
5. OWASP ZAP
6. John the Ripper
7. Metasploit
8. OpenVAS
9. Wazuh
10. Autopsy

প্রথমে প্রতিটি Tool-এর কাজ বুঝুন, তারপর নিজের Lab-এ Practice করুন।

## **১১. Practice করার জন্য Free Platform**

- TryHackMe — [Practice Here](https://tryhackme.com/?utm_source=chatgpt.com)
- Hack The Box — [Practice Here](https://www.hackthebox.com/?utm_source=chatgpt.com)
- PortSwigger Academy — [Practice Here](https://portswigger.net/web-security?utm_source=chatgpt.com)
- OverTheWire — [Practice Here](https://overthewire.org/wargames/?utm_source=chatgpt.com)

## **১২. আপনার শেখার অগ্রগতি যাচাই**

**Cyber Security Practical Checklist**

# **0%**

Nmap দিয়ে নিজের Lab Scan

Wireshark দিয়ে Packet Analysis

Linux Command Practice

Python দিয়ে Password Checker

Burp Suite দিয়ে Test Website Analysis

OWASP ZAP দিয়ে Vulnerability Scan

Wazuh দিয়ে Security Monitoring

Autopsy দিয়ে Digital Forensics

0 / 8 Practical কাজ সম্পন্ন

**একটি গুরুত্বপূর্ণ কথা:** VirusTotal-এ ব্যক্তিগত বা গোপন File Upload করবেন না। Free Service হলেও আপলোড করা File অন্যদের কাছে বিশ্লেষণের জন্য উপলব্ধ হতে পারে।

## **এবার আপনার জন্য পরবর্তী ধাপ**

আমি চাই আপনি শুধু Tool-এর নাম মুখস্থ না করে প্রতিটি Tool বাস্তবে ব্যবহার করতে শিখুন।

আগামীকাল থেকে প্রতিদিন একটি করে Tool নিয়ে Lesson, Installation Guide, Command এবং Practical Exercise দিতে পারি।

💻প্রতিদিন একটি Cyber Security Tool শেখাওTap to set up