## 1. Press: **Command + Search Key** to open `Terminal`
## 2. Type `bash` to enter bash mode
## 3. Run this command to check the current/default delay time:
```
sysadminctl -screenLock status
```
## Outputs:
<img width="1182" height="220" alt="image" src="https://github.com/user-attachments/assets/22695c96-7c32-4e60-b43b-d9bebb122ad9" />

## 4. The default time was: `300 seconds : 5 minutes`
## 5. To Change it Run:
```
sysadminctl -screenLock 60 -password -
```
## 6. I will be prompted for my System Administrator Password
## 7. Check the Status once more to ensure the change:
## Outputs:
<img width="1182" height="298" alt="image" src="https://github.com/user-attachments/assets/21a9d8c5-392f-482e-8dfd-31dd044a3b77" />

***

## 1. That was just an example.
## 2. The time I truly want is: `4 minutes : 240 seconds`
## 3. Proper Flow looks like:
<img width="1182" height="315" alt="image" src="https://github.com/user-attachments/assets/7b4e8f85-19ba-47eb-a3cd-b687e29f396a" />
