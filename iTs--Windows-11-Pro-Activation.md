Getting Started
What you first need to do is open CMD (Command Prompt) as Administrator by pressing  + R.

And now type in cmd.exe in the box

It should now look as something like this:

image

Now press the 3 keys Ctrl + Shift + Enter.

Now you should have something like this:

UAC Permissions

Now, click on Yes

Now you have something like this:

Windows Command Prompt

The commands
Now, type the following command: slmgr.vbs /upk
Note: this will remove your current activation key!

Now it will give an message, click on OK

And now this command: slmgr.vbs /cpky

It will give an message once again, and click on OK again

And now type this command: slmgr.vbs /ckms

Once again click on OK when you get an message

Edition upgradable check command
Now we are going to check of your edition is supported to upgrade to Pro.

Run the following command to check this: DISM /online /Get-TargetEditions
If you see Professional in the list, then you can upgrade your Windows edition to Pro for free!
Running Windows Pro installer
Now, copy and paste this complete command:
sc config LicenseManager start= auto & net start LicenseManager

sc config wuauserv start= auto & net start wuauserv

changepk.exe /productkey VK7JG-NPHTM-C97JM-9MPGT-3V66T

exit

It will run an installer and you will see an message: % complete

Now wait until it's 100% and then you get an error (This is normal, this needs to happen.)

When you get the error, just click Exit and then reboot your pc.

You will now see an message that he is running updates and is installing features, just wait until its done and check info in settings, You will see that Windows 10/11 Pro is installed! (May show Windows Enterprise, but will be Windows Pro!!)

But we are not done, You will see that it isn't activated and that you can't change some settings, now we are going to fix that!

Activating Windows Pro
Now we are going to activate Windows Pro for free. Choose one of the methods below. The third method is recommended, as this will activate it permanently. This requires you to have a Microsoft account associated with your device.

Method 1 For Activating Windows Pro
Now we are going to run some other commands to activate Windows 10/11 Pro.

Press  + R.

It looks like this again:

Run Dialog With 'cmd.exe' Text In It

Press Ctrl + Shift + Enter

You will get an message, just click on Yes

Now you will get an Command Prompt.

Type the following commands one for one to activate:

slmgr /ipk W269N-WFGWX-YVC9B-4J6C9-T83GX

slmgr /skms kms8.msguides.com

slmgr /ato

Note: This does not always work. When running slmgr /ato it does not always work, but keep trying. When it doesn't, try one of the other methods below. If it was successful, you now have Windows 10/11 Pro and it activated! You can check settings to see it.

Method 2 For Activating Windows Pro
There's another method with a batch file.

Download it by [clicking here](https://freakinsoftmania.unaux.com/projects/githubgist/Activate_Windows_10_And_11_Pro_Free.bat).

It will start to download. Click Save (As) to save it. Now we need to open Windows Explorer. First, press the keyboard keys  + R.

Type explorer.exe in the box and click Enter on your keyboard or click OK.

Now it will open Windows Explorer. You're here now: Windows Explorer On Start With Windows 11

Click on Downloads, or go to the directory where you saved the downloaded batch file. Now you are here (or on a different place): Downloads Folder With Batch File On Windows 11

Click on the batch file 1 time, then right click and click Run As Administrator. It will ask for UAC permissions. Click Yes now. Now a console windows will open. Wait until it says <product activation succesfull>. Now you activated Windows Pro for free! It also asks if you wanna see someone's blog. Press Y if you want to and N if you don't want to see.

Method 3 For Activating Windows Pro Permanently
Note: This method requires you to have a Microsoft account connected! This is the method most people may use as this one activates it PERMANENT.

Download the batch file by [clicking here](https://freakinsoftmania.unaux.com/projects/githubgist/Windows_10_And_11_Permanent_Activator_Tool.bat).
Now it will start downloading this file and click Save if asked. Now open Windows Explorer. Go to the directory where it got downloaded, and double click it. It will open a Command Prompt Console (Windows Terminal, Windows Console Host or any other). It will soon ask UAC permissions, and then click Yes. Now when you see a menu with options, click 2 on your keyboard. Now wait until it is done! And it is activated!