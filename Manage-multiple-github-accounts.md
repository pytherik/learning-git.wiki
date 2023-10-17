# Manage multiple github accounts

### SSH Keys erzeugen 

Zuerst muss für jeden Account ein SSH key erzeugt werden

```
ssh-keygen -t ed25519
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/kdeb/.ssh/id_ed25519): id_erik-berndt  # Name kann beliebig gewählt werden
Enter passphrase (empty for no passphrase):       # kann leer bleiben
Enter same passphrase again: 
Your identification has been saved in id_erik-berndt
Your public key has been saved in id_erik-berndt.pub
The key fingerprint is:
SHA256:iFkwZ5BxxxxxxxxxxxxxxxxxxxxpcOzNYsinJj3qQ kdeb@kdeb
The key's randomart image is:
+--[ED25519 256]--+
|=o+=Boo          |
|oBoB+ö           |
|=.L.B * .        |
|.z . # B         |
|  . * S O        |
|..+... .         |
|.+ =             |
|  E .            |
|                 |
+----[SHA256]-----+
```
> Auf Windows muss eventuell der SSH Agent nachinstalliert werden:  
> PowerShell als Admin  
```
$ Get-Service ssh-agent | Set-Service -StartupType Automatic -PassThru | Start-Service
$ start-ssh-agent.cmd
```
### SSH Agent

danach werden die private keys im SSH Agent eingetragen:
```
$ ssh-add -l   # Auflistung aller vorhandenen Einträge
The agent has no identities.
$ ssh-add ~/.ssh/id_erik-berndt
$ ssh-add ~/.ssh/id_rsa           # der zweite key, der bei mir schon angelegt war!
$ ssh-add -l    # sieht dann in etwa so aus:
3072 SHA256:7oe3NLftXS3x39tQVxxxxxxxxxxxxxx/wStHEHe5KQ kdeb@kdeb (RSA)
256 SHA256:iFkwZ5BssGiVJtBo5xxxxxxxxxxxxxxzNYsinJj3qQ kdeb@kdeb (ED25519)
```
### github: public key hinterlegen

Jetzt muss auf jedem github Account ein eigener public key hinterlegt werden:
```
$ cat ~/.ssh/id_erik-berndt.pub
 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5xxxxxxxxxxxxxxxxxOIZkMijAc5AzLOzbFujXvrXazYsF4n kdeb@kdeb 
```
diesen kopieren und in den globalen github Settings eintragen  
  
Settings -> SSH and GPG keys -> Button 'New SSH Key'  

und dort einen aussagekräftigen Namen wählen  

 
### SSH config file 

wenn noch keine config Datei existiert, muss diese angelegt werden:
```
$ touch ~/.ssh/config
```
darin wird für jeden Account ein Eintrag erstellt:
```php
...
...
 22 # Default github account: pytherik
 23 Host github.com      # dieser Name kann nachträglich geädert werden ohne dass weitere Aktionen nötig sind                                                    
 24    HostName github.com                                                      
 25    PreferredAuthentications publickey                                       
 26    IdentityFile ~/.ssh/id_rsa                                               
 27                                                                             
 28 # Other github account: erik-berndt                                         
 29 Host erik-berndt     # dieser Name kann nachträglich geädert werden ohne dass weitere Aktionen nötig sind                                                       
 30    HostName github.com                                                      
 31    PreferredAuthentications publickey                                       
 32    IdentityFile ~/.ssh/id_erik-berndt 
...
...
```
### Verbindung testen

```
$ ssh-keyscan github.com >> .ssh/known_hosts 
# github.com:22 SSH-2.0-babeld-dd067d10
# github.com:22 SSH-2.0-babeld-dc5ec9be
```
wenn alles geklappt hat:
```
$ ssh -T git@github.com
Hi pytherik! You've successfully authenticated, but GitHub does not provide shell access.
$ ssh -T git@erik-berndt
Hi erik-berndt! You've successfully authenticated, but GitHub does not provide shell access.
```
### git clone 

zum klonen vom jeweiligen Account muss man den Alias Host, den man  
in der ~/.ssh/config eingetragen hat verwenden:
```
$ git clone git@github.com:pytherik/<name_des_repos>.git  # beim default account ist keine zusätzliche Angabe nötig!
$ git clone git@erik-berndt:erik-berndt/<name_des_repos>.git # hier aber schon!!
```
> default account weil der hier gewählte Hostname dem von github vorgegebenen entspricht, d.h  
> beim kopieren der SSH-Adresse sowieso eingetragen ist!!
