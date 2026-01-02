You can make the scenarios take longer or shorter by changing some configuration settings on the Config tab.

<img width="576" height="529" alt="Screenshot 2026-01-02 155321" src="https://github.com/user-attachments/assets/51a14987-7063-4f4d-9391-a95554aa6e8a" />

Here is what each setting does as well as its default and current maximum settings that can be applied:

    randomusernumber           The number of user accounts to generate on the VM.  Default is **6** Max is **54**
    randomgroupnumber          The number of group accounts to generate on the VM.  Default is **3** Max is **16** 
    randomfakeusernumber       The number of fake user accounts to generate on the VM. Default is **2** Max is **27**
    randomfakegroupnumber      The number of fake group accounts to generate on the VM.  Default is **2** Max is **17**
    randomprogramnumbers       The number of safe programs to install. Default is **3** Max is **6**
    randommalwarenumbers       The number of malware programs to install. Default is **2** Max is **3**
    randommanualmalwarenumbers The number of manualmalware programs to install. Default is **2** Max is **6** Note: these programs are harder to get rid of without special software.
    randomunauthorizednumbers  The number of unauthorized programs to install.  Default is **1** Max is **5**
    numberofbuiltingroups      The number of builtin groups that users will be added to. Default is **1** Max is **2**
    passwordchangedate         This is the date that user accounts should be created so that we can check if their passwords were reset.  Default is **2025-01-01** Max should be at least 30 days prior to whatever today is
    randomscheduledtasks       The number of scheduled tasks to create that need to be removed.  Default is **2** Max is **6**


The Max can be increased by adding more users, programs, etc to the config files and scripts.