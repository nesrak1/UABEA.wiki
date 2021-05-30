## Windows

After UABEA crashes, open event viewer and look in Windows Logs -> Application. There should be a .NET Runtime error. Do NOT paste the Application Error as it does not contain any useful information. Copy and paste the stack trace from there into your github issue so I can see what's going wrong.

Like this:
![image](https://user-images.githubusercontent.com/12544505/116024164-3a70ea00-a613-11eb-80f2-be574ed79222.png)