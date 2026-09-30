## 1. Press: **Command + Search Key** to open `Terminal`
## 2. Type `bash` to enter bash mode
## 3. Run this command to check the current/default delay time:
```
sysadminctl -screenLock status
```
## Outputs:
<img width="1182" height="220" alt="image" src="https://github.com/user-attachments/assets/22695c96-7c32-4e60-b43b-d9bebb122ad9" />

## 4. The default time was `300 seconds : 5 minutes`
## 5. To Change it Run:
```
sysadminctl -screenLock 60 -password -
```
## I will be prompted for my System Administrator Password
## Check the Status once more to ensure the change:
## Outputs:
<img width="1182" height="209" alt="image" src="https://github.com/user-attachments/assets/a8e19839-b802-4052-9134-a6f7870c8df1" />
