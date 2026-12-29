# Phishing Email Detection and Awareness Report
Task 2 · Cyber Security track · Kabilesh

*All samples are constructed for training, using reserved .example domains and defanged links. Header results are illustrative, not captured from real mail.*

## Executive summary
Five constructed emails were classified as 3 Phishing, 1 Suspicious and 1 Safe. Passing SPF, DKIM and DMARC did not make a message trustworthy.

## Objectives
- Identify phishing indicators
- Classify emails as Safe, Suspicious or Phishing
- Explain techniques in plain language
- Give user awareness guidelines

## Tools
Email header analysis, browser tools

## Summary
Of 5 samples: 3 phishing, 1 suspicious, 1 safe.

| Sample | Verdict | Risk |
|---|---|---|
| 1. Password expiry | Phishing | High |
| 2. Unpaid invoice | Phishing | High |
| 3. CEO gift cards | Phishing | High |
| 4. Shared document | Suspicious | Medium |
| 5. Monthly newsletter | Safe | Low |

## Method
- Check the sender's full address and Reply-To.
- Read SPF, DKIM and DMARC results.
- Inspect links without opening them, and attachment names.
- Look for urgency, secrecy, money or password requests.
- Classify: clear malicious intent = Phishing; unverified warning signs = Suspicious; none = Safe.

## Analysis
### 1. Password expiry (Phishing · High risk)

```text
From: IT Helpdesk <admin@examp1e-corp.example>
Reply-To: reset@mailbox-check.example
Authentication: SPF fail · DKIM none · DMARC fail
Subject: URGENT: Password expires in 2 hours

Dear user, your password expires today. Verify now or lose access.
hxxp://examp1e-corp[.]example/login
```
**Indicators**
- Look-alike domain: digit 1 replaces letter l
- Reply-To goes to an unrelated domain
- SPF and DMARC fail
- Two-hour deadline, generic greeting

**Technique:** Credential harvesting: a fake login page collects the password.  
**Action:** Do not click. Report to IT. If a password was entered, change it and sign out all sessions.

### 2. Unpaid invoice (Phishing · High risk)

```text
From: Accounts <billing@vendor-pay.example>
Reply-To: billing@vendor-pay.example
Authentication: SPF pass · DKIM pass · DMARC pass
Subject: Overdue invoice 4471

Please open the attached file and enable content to view the invoice.
Attachment: Invoice_4471.pdf.exe
```
**Indicators**
- Double extension hides a program
- Asks to enable content
- Unknown vendor, no order reference
- Authentication passes: it only proves the sending domain, not honesty

**Technique:** Malware delivery through a disguised attachment.  
**Action:** Do not open. Report and delete. If opened, disconnect the device and call IT.

### 3. CEO gift cards (Phishing · High risk)

```text
From: Managing Director <md.office@freemail.example>
Reply-To: md.office@freemail.example
Authentication: SPF pass · DKIM pass · DMARC pass
Subject: Quick favour

I am in a meeting. Buy gift cards and send me the codes. Keep this private.
No link
```
**Indicators**
- Executive name on a free mail address
- Gift card request
- Secrecy and urgency
- No link or attachment, so filters may miss it

**Technique:** Business email compromise: impersonating authority to get money.  
**Action:** Confirm by phone on a known number. Never send codes by email.

### 4. Shared document (Suspicious · Medium risk)

```text
From: Docs Share <notify@docs-share.example>
Reply-To: notify@docs-share.example
Authentication: SPF pass · DKIM none · DMARC none
Subject: A file was shared with you

A colleague shared 'Salary_Review'. Sign in to view.
hxxps://docs-share[.]example/s/9f2k
```
**Indicators**
- Sender does not name the colleague
- Curiosity bait (salary)
- No DKIM or DMARC
- Sign-in needed on an unfamiliar site

**Technique:** Possible credential lure. Not proven without checking the link.  
**Action:** Ask the colleague directly. Open shared files from your own drive, not the email.

### 5. Monthly newsletter (Safe · Low risk)

```text
From: HR Team <hr@example-corp.example>
Reply-To: hr@example-corp.example
Authentication: SPF pass · DKIM pass · DMARC pass
Subject: December newsletter

Holiday calendar and updates are on the intranet, under HR.
No link
```
**Indicators**
- Correct company domain
- All authentication checks pass
- No request for passwords, money or urgency

**Technique:** None detected.  
**Action:** No action needed.

## Prevention guidelines
### Users
- Pause on urgent or secret requests.
- Type known site addresses yourself.
- Verify payment requests by phone.
- Report suspicious mail, even after clicking.

### Organisation
- Enforce SPF, DKIM and DMARC.
- Use phishing-resistant multi-factor authentication.
- Block executable attachments and tag external mail.
- Run regular awareness training and provide a report button.

## Incident response: if someone clicked
- Disconnect the device if a file was opened
- Change the password from a clean device and end active sessions
- Tell IT, with the original email
- Check mail forwarding rules and account activity
- Contact the bank at once if money or card details were sent

## Quick awareness checklist
| Check | Ask yourself |
|---|---|
| Sender | Is the full address correct? |
| Request | Does it ask for money, codes or passwords? |
| Pressure | Is it urgent or secret? |
| Link | Where does it really go? |
| Attachment | Was I expecting it? |

## Limitations
The samples and header results are constructed for training. Real detection also needs full headers and safe link analysis.

## Conclusion
Technical filters and user habits work together. Verifying unusual requests through a second channel stops many attacks.

## References
- CISA phishing guidance: https://www.cisa.gov
- Anti-Phishing Working Group: https://apwg.org

## Repository contents

- `README.md`: this report
- `index.html`: print-ready version
