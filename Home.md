# Welcome to the Trishul wiki!

# Options with Trishul

## Directory Path Specification

The **-d** or **--dir** option can be used to specify the directory to start search from 

**Note: Trishul will always start a recursive search from the directory specified, considering it as the root node to start from** 
```bash
./trishul -d fake_dir


 _______   _     _           _             __   ___  
|__   __| (_)   | |         | |           /_ | / _ \ 
   | |_ __ _ ___| |__  _   _| |________   _| || | | |
   | | '__| / __| '_ \| | | | |______\ \ / / || | | |
   | | |  | \__ \ | | | |_| | |       \ V /| || |_| |
   |_|_|  |_|___/_| |_|\__,_|_|        \_/ |_(_)___/ 
   
Author: z3r0day
Copyright (c) 2021


[ERROR] Directory path:fake_dir not found
```

## File Name Specification 

The **-f** or **--file** option can be used to specify *keywords* to look for in filenames during recursive search

**Note1:**  Keep in mind that **-f** specifies the keywords to look for in filenames but not a complete specific file name itself

**Note2:** Another important thing to keep in mind is that when you specify custom file names you also need to specify custom keywords to look for that is you can-not specify file name alone and then let Trishul search for specific strings inside files on its own. So if you specify a custom file name keyword then you also need to specify a custom string or strings to look for in them

**Note3:** Incase you only need to specify a filename you can just specify a random keyword and also specify verbose value of **1** which has two purposes one of which is to display all files found before scanning them and other is discussed later, you can specify it with **-v 1** or **--verbose 1**
```bash
./trishul -d ./ -f 'pass' -s 'fake' -v 1


 _______   _     _           _             __   ___  
|__   __| (_)   | |         | |           /_ | / _ \ 
   | |_ __ _ ___| |__  _   _| |________   _| || | | |
   | | '__| / __| '_ \| | | | |______\ \ / / || | | |
   | | |  | \__ \ | | | |_| | |       \ V /| || |_| |
   |_|_|  |_|___/_| |_|\__,_|_|        \_/ |_(_)___/ 
   
Author: z3r0day
Copyright (c) 2021


[VERBOSE] File-Names: ['./passwd.txt', './password.txt']
----------------------------------------------------------------------------------------------------
[INFO] scanning ./passwd.txt
[INFO] scanning ./password.txt
```
