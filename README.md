# USE OF RECOLL IS AT YOUR OWN RISK
Prosecutors need to be aware that some programmes have a dual use. They have a legitimate function but can also be used for criminal purposes. 
Recoll is an educational purposes only tool, that may only be used for teaching how to prevent yourselves from malicious coded files on the internet.

When downloading or using Recoll, the user accepts that the creator of this tool (gitjappa) will not be held responsible of any illegal actions done with this tool.

# Recoll
### Introduction:
Hey, I'm GitJappa. I wanted to design a tool to teach people on the internet how dangerous and harmful files online can be.

How can you detect if your computer is infected by a RAT (remote access trojan), keylogger or spy/stalkware.

1. If you see any lag between when you typed something on your keyboard and when it appears on your screen, you might have been infected by a keylogger.
2. If you see your camera light randomly lighting up, you might have been infected by a RAT or spy/stalkware.
3. If your computer blows harder then normal when task manager isn't open, but when it's open, your computer blows normal, you are likely infected by malware. (Also if you cannot open task manager, thats a sign of dcrat or any other rat)

What to do now?

1. Open cmd, type netstat and press enter, if you see things like this:
  TCP    10.18.##.###:51260     104.18.21.219:https    ESTABLISHED
You are likely dealing with a keylogger what is runned on discord.

Options then:
1. reinstall windows
2. Boot up in safe mode and open taskmgr or things you couldnt open and check them.
3. Go to the folder where the apps are that startup after reboot and try to notice if something unusual is there.
4. Do netstat -ano, get the PID of the app and taskkill /f /im (PID) and it should end


Its ~109mb, so i cannot post it here, but i can give you the mediafire link: https://www.mediafire.com/file/7f97flvyhxhz73l/recoll.exe/file
Source code is also in this repo
