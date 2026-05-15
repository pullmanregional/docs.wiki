# GIT Command Reminders

## Clone a Repo
```
git clone <HTTPS URL> 
git submodule init
git submodule update
```

## Hugo
```
git submodule update --init -f -- "metrics-site/themes/hugo-book" 
#Force flag was required for some reason here. 
```
## Revert / Reset a Commit
```
git reset --hard <branch id>
git push origin main --force
```
You will probably need to unprotect the branch in Gitlab: 
Unprotect the branch in order to force. 
https://gitlab.com/pullmanregional/prh-dashboards/-/settings/repository#js-protected-branches-settings

# SSH

## Generate Public/Private Keys
```
ssh-keygen
```
Private should be in your C:\Users\\id\\.ssh folder
Public goes to the /home/user/.ssh folder on Linux
## SSH via Terminal
```
#Hetzner VM
ssh -i  id_rsa <user>@5.78.119.241
```
```
#Financial Dashboard VM
ssh -i  id_rsa <user>@5.78.119.241
```
# Install Python Like Josh
## Install Python
You can install python from the windows store. 
## 
```
cd c:\
mkdir devtools
cd devtools
mkdir pythonPackages
cd pythonPackages
mkdir bin
pip install uv --target="C:\devtools\pythonPackages\"
pip install pytest --target="C:\devtools\pythonPackages\bin"
```

Search for environment variables edit the Paths so the terminal knows where you installed at. 
<img width="1548" height="584" alt="image" src="https://github.com/user-attachments/assets/ac8650cf-24d6-4511-90ac-1e7b7c0f9f51" />



