# Static-Website
 
This is my project to leverage Azure in hosting a static website that displays my resume. This achieved having an easy-to-access web version of my Resume and also gives me more experience with Azure and Cloudflare.
 
**I will be using a modified version of my Resume with my personal information removed**
 
---

## Table of contents

1. [Initial Setup](#1-Initial-Setup)
2. [Cloudflare and Completion](#2-Cloudflare-and-Completion)
3. [Monitoring setup and final thoughts](#3-Monitoring-setup-and-final-thoughts)
4. [CI/CD](#4-CI/CD)
---

## 1. Initial Setup
 
<img width="1706" height="600" alt="Screenshot 2026-12-13 233857" src="https://github.com/user-attachments/assets/0076f32a-10fd-4ee2-85a6-00e7cd74a504" />

a. Exported my Resume as a HTML file and used AI to create a CSS to replicate the look of my Resume in its PDF form. Created a quick 404 error page in MS Word and exported that also to HTML. No CSS as I did not care about the styling.
 
<img width="1707" height="1144" alt="Screenshot 2026-12-13 191740" src="https://github.com/user-attachments/assets/85b43711-d256-4eed-829b-217bedea2b20" />

 b. Storage account is created and Static Website is enabled. Entered the [index document name](index.html) and the [Error document path](404.html).
 
<img width="1704" height="308" alt="Screenshot 2026-12-13 191810" src="https://github.com/user-attachments/assets/1c5accef-1450-401a-880e-ce4aba4fba4e" />

 c. Website is up, just need to upload the index and error document. URL will be cleaned up with a custom domain name that I purchased.
 
<img width="1694" height="577" alt="Screenshot 2026-12-13 233602" src="https://github.com/user-attachments/assets/5a7f3e16-4b27-4372-89d8-961d5332a7bf" />

 d. Files are uploaded.
   
---

## 2. Cloudflare and Completion

<img width="1683" height="1204" alt="Screenshot 2026-12-13 233353" src="https://github.com/user-attachments/assets/8cc8adfc-2bfc-4bb3-a364-907289a915cb" />
<img width="1689" height="1213" alt="Screenshot 2026-12-13 233418" src="https://github.com/user-attachments/assets/22357f53-dfd1-42f2-b98d-f994603111cf" />
<img width="1685" height="1001" alt="image" src="https://github.com/user-attachments/assets/cd3a902c-9792-4c52-87b4-96ba853751c2" />

 a. Purchased a domain and created the DNS records. CNAME to point the Azure domain name to [www.davidha.fyi](https://www.davidha.fyi) and an A record so davidha.fyi can be entered without the www . Both records are proxied to take advantage of Cloudflare's caching and performance, set SSL to strict, and enabled Cloudflare Turnstile (Cloudflare's captcha-alternative) to help filter out bots.
 
   **(Why I chose Cloudflare over Azure Front Door was mainly due to cost. Azure Front Door is approx. $35/month while Cloudflare has a free tier. Perfect for home lab project like mine.)**
   
   (An issue a ran into was that Azure couldn't verify the domain. I double-checked the CNAME DNS record for any typos but it was fine. Turns out the fix was to change the CNAME record's proxy status from "proxied" to "DNS Only". With it set to proxied Cloudflare was hiding the real CNAME so Azure could never verify. Once set to DNS Only and giving it a few minutes, Azure could then verify and I then was able to change it back to proxied.)

 
<img width="1685" height="1046" alt="Screenshot 2026-12-13 233513" src="https://github.com/user-attachments/assets/f939b3d8-421b-4366-a062-8cb087a4a03c" />

 b. Went into the Storage Account > Networking and entered the custom domain.
 
<img width="1710" height="1427" alt="Screenshot 2026-12-18 202249" src="https://github.com/user-attachments/assets/6beaa2c4-f16d-41de-869f-0bf3a20b0d50" />

c. Custom domain works and the Resume is appearing properly.

<img width="1217" height="326" alt="image" src="https://github.com/user-attachments/assets/8d504834-7f96-41f0-9434-7205ba389095" />

d. **12/28/26 Update**. I was seeing a decent amount of traffic coming from Europe and Asia so I created a WAF security rule to block all connections outside the U.S. Tested on a separate device by connecting to a VPN server outside the U.S. Shows blocked on the device and you can see that one security event was logged.

<img width="2666" height="1235" alt="image" src="https://github.com/user-attachments/assets/dcd06ec9-3ee8-47e2-8fd9-7c9f0d1b00cc" />

e. A lot of traffic getting block outside of the U.S. I imagine majority of this traffic are just bots scraping the web. 

---

## 3. Monitoring setup and final thoughts

 
<img width="1171" height="727" alt="Screenshot 2026-12-16 142724" src="https://github.com/user-attachments/assets/5072a7b9-9964-4424-9e11-b638180e4a0f" />
<img width="1438" height="489" alt="image" src="https://github.com/user-attachments/assets/6b629595-474d-44bc-a84c-b939e91252ae" />
<img width="1174" height="729" alt="Screenshot 2026-12-16 143218" src="https://github.com/user-attachments/assets/0f28f941-9926-4a33-87c8-d4366aeb6ae2" />

a. Now the availability monitoring is turned on, changed the URL to test and confirmed the alerts are working. Changed back the URL and received the notification that it has been resolved.
 
b. [www.davidha.fyi](https://www.davidha.fyi)

---

## 4. CI/CD

<img width="1702" height="731" alt="Screenshot 2026-12-26 174751" src="https://github.com/user-attachments/assets/4c451e32-a314-49f3-8936-0604650ea5e8" />
a. To automate deployment so I don't have to upload the file to Azure, then Github, and then purge the Cloudflare cache. Created the App registration in Azure and named in 'github static website'.


<img width="1705" height="592" alt="Screenshot 2026-12-26 174836" src="https://github.com/user-attachments/assets/9903312d-5376-4d12-8791-06fe59053794" />
b. Created the API token in Cloudflare for the automated cache purge.  


<img width="1704" height="704" alt="Screenshot 2026-12-26 173344" src="https://github.com/user-attachments/assets/8116f8f9-8783-4979-9185-5edccad635a0" />
c. Created the action in Github, ran the workflow manually, and show a green check mark for success.
 Alot of good information here that helped me https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-static-site-github-actions?tabs=openid
