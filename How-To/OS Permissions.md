## This applies to Linux
[Original Issue Posting](https://github.com/clara-j/media_cleaner/issues/2#issuecomment-547319398)

[What the error looks like in the server logs.](https://pastebin.com/raw/nsFvPw35)

[What the error looks like in the console output.](https://pastebin.com/raw/R0wDYUcr)

For anyone else who may run into this issue; as @clara-j mentions you will need to add emby to the group that has permissions to delete your media and then make the group permission for that folder rwx. BUT, this will also give any other users in your group rwx permissions allowing them to delete media.

The better option is to specifically give the user emby rwx permissions using an Access Control List.

## You only need to do **ONE** of the following...

### **Easy more secure way:**
Create an ACL to specifically give emby permission to delete media without giving every user added to your group permission to delete media.

Setup an access control list giving the user emby permission to delete existing media files:
```bash
setfacl -m u:emby:rwx -R /path/to/your/media/folder
```
Setup a defualt access contol list giving the user emby permission to delete future media files:
```bash
setfacl -d -m u:emby:rwx -R /path/to/your/media/folder
```
--------------------------------------------------------------------------------------------------------------

### **Easy less secure way:**
Add emby to your group (replace _yourgroupname_ with the name of the group that owns your media folder)
```bash
usermod -a -G yourgroupname emby
```
Change the permissions of your media folder so anyone in your group can delete media
```bash
chmod -R g+rwx /path/to/your/media/folder
```
--------------------------------------------------------------------------------------------------------------

### **Applies if using ```setfacl``` with a RaidZ pool:**
```bash
sudo zfs set aclinherit=passthrough PoolName/zfsName
```
```bash
sudo zfs set acltype=posixacl PoolName/zfsName
```