Go to https://www.microsoft.com/en-us/software-download/windows11. 
**DO NOT CLICK THE DOWNLOAD NOW BUTTON**.  We need to make sure that we get the professional version of Windows 11 for this to work.

Scroll down to the **Download Windows 11 Disk Image (ISO) for x64 devices** section.

Click the drop-down box and select the **Windows 11 (multi-edition ISO for x64 devices)** option.
<img width="1076" height="433" alt="Screenshot 2025-12-22 104253" src="https://github.com/user-attachments/assets/86318235-f6e5-4c92-ab3c-9993ee48fd2c" />
Click **Confirm**.
 
Select the language that you want to use for the pre-installation and click **Confirm**. 
<img width="1274" height="333" alt="Screenshot 2025-12-22 104444" src="https://github.com/user-attachments/assets/ef1015a8-3d7f-4d22-9df7-9882b4922388" />

Click the **64-bit Download** button.
<img width="1191" height="347" alt="Screenshot 2025-12-22 104750" src="https://github.com/user-attachments/assets/c299ed7c-1688-4397-8e99-653206c74378" />

Once the download is complete, open VMWare Workstation.
Click **File** and then click **New Virtual Machine**. 
<img width="1241" height="489" alt="Screenshot 2025-12-22 150702" src="https://github.com/user-attachments/assets/e9ad42e2-af1b-4876-a99e-ce8922379c54" />
 
When the New Virtual Machine wizard opens, Click **Custom**, and then click **Next**.
<img width="428" height="433" alt="Screenshot 2025-12-22 150940" src="https://github.com/user-attachments/assets/8e16446a-2947-45b1-93fc-2185af04bc12" />

Ensure that Hardware compatibility is set to **Workstation 17.5 or later** and click **Next**.

<img width="430" height="428" alt="Screenshot 2025-12-22 151259" src="https://github.com/user-attachments/assets/05720b11-e690-4cfe-8c82-223381f10c92" />

In the Guest Operating System Installation, select **Installer disc image file(iso)** and click **Browse**.
Select the Windows 11 iso file that you downloaded and click Next.

<img width="426" height="428" alt="Screenshot 2025-12-22 151446" src="https://github.com/user-attachments/assets/2b57250f-c0eb-43cf-b3b0-047bce408e8b" />

Pick a name and location for your virtual machine and click **Next**.  If your computer does not have a lot of storage space, you can use a USB drive or memory card that has enough space.

<img width="429" height="429" alt="Screenshot 2025-12-22 152354" src="https://github.com/user-attachments/assets/a3e111e2-577f-4801-8005-d5c97f293583" />
 
Windows 11 needs to have TPM enabled, you need to set or generate an encryption password and click Next (you won't need to use this in the future because this is just a practice environment).

<img width="427" height="433" alt="Screenshot 2025-12-22 152752" src="https://github.com/user-attachments/assets/55025406-bd75-4284-a8e4-99a43d79637d" />

Select **UEFI **and ensure that **Secure boot** is turned on.

<img width="427" height="426" alt="Screenshot 2025-12-22 153045" src="https://github.com/user-attachments/assets/78d9fd2f-8a7f-4012-bf02-fb02d51e4fac" />

Choose the number of processors and cores to use in the VM and click **Next**.  If you try to select more than your computer is capable of using, you will see an error. 

<img width="423" height="427" alt="Screenshot 2025-12-22 153207" src="https://github.com/user-attachments/assets/3556e55e-e826-46a2-9031-0126a4163d3e" />

Choose how much RAM to allocate for your virtual machine and click **Next**.  The more RAM you allocate is better, but make sure that you have enough system resources to do it.  4 GB is the minimum, but will be slow.

<img width="426" height="427" alt="Screenshot 2025-12-22 153405" src="https://github.com/user-attachments/assets/c9414546-b615-4209-8775-f1df516536d9" />
 
Select a network type that will give your VM access to the Internet and click **Next**.   

<img width="420" height="426" alt="Screenshot 2025-12-22 153724" src="https://github.com/user-attachments/assets/28a6ebef-0398-47c4-9b6f-5f6e86716763" />

Use the default IO Controller and click **Next**. 

<img width="415" height="434" alt="Screenshot 2025-12-22 153842" src="https://github.com/user-attachments/assets/edb72dca-824f-4a23-9fac-2b414ec1cc93" />

Select the NVME disk type, and click **Next**.

<img width="423" height="430" alt="Screenshot 2025-12-22 153927" src="https://github.com/user-attachments/assets/b7dc5250-0c69-42bc-929d-76d2024cc755" />
 
Select Create a new virtual disk and click **Next**. 

<img width="431" height="433" alt="Screenshot 2025-12-22 154022" src="https://github.com/user-attachments/assets/5f560698-de98-4d4d-91ee-1573e3f798ce" />

Specify the maximum disk size. You should use 64 GB, but may be able to get by with 45 GB if you do not have enough disk space.  DO NOT choose to allocate all disk space now (this allows the disk file to only use as much space as it needs instead of using its entire allocation). Click **Next**.

<img width="428" height="431" alt="Screenshot 2025-12-22 154245" src="https://github.com/user-attachments/assets/c288df09-3be0-4958-a09c-84da36c2217d" />

Accept the default disk name and click **Next**. 

<img width="428" height="429" alt="Screenshot 2025-12-22 154551" src="https://github.com/user-attachments/assets/3aee248e-81be-425c-8a49-c9311f2f6e5f" />
 
Double-check the settings and click **Finish**.

<img width="421" height="430" alt="Screenshot 2025-12-22 154617" src="https://github.com/user-attachments/assets/d02cba5f-60d9-42e0-a478-6b51e7f1b1d0" />

When it reboots click inside the window and press a key to boot from the CD or DVD when prompted.

Select the Language and time format to install Windows with, then click **Next**.

<img width="969" height="726" alt="Screenshot 2025-12-30 132111" src="https://github.com/user-attachments/assets/51703a9f-835f-4375-88c2-6ed250cd5036" />

Select your keyboard language and click **Next**.

<img width="727" height="568" alt="Screenshot 2025-12-30 132140" src="https://github.com/user-attachments/assets/fbe177b9-f1ff-4875-8e9f-b5cbe6243610" />

In the Select setup option window, choose **Install Windows 11** and place a check mark in **I agree everything will be deleted including files, apps and settings**.  Click **Next**.

<img width="719" height="569" alt="Screenshot 2025-12-30 132226" src="https://github.com/user-attachments/assets/aa3b3030-a9fd-41b4-81cd-e9d2cab80aa1" />

In the Product key window click **I don't have a product key**. 

<img width="728" height="573" alt="Screenshot 2025-12-30 132250" src="https://github.com/user-attachments/assets/0bc69330-615d-4978-aabf-7917141c8fdf" />

IMPORTANT: In the Select Image window, click to select **Windows 11 Pro** (versions like Home and Education may not have the features that are needed, and Pro is the most common version that businesses use).  Click Next.

<img width="732" height="573" alt="Screenshot 2025-12-30 132510" src="https://github.com/user-attachments/assets/a9a0b55c-7042-4fd2-831a-d1e5553bfb26" />

In the Applicable notices and license terms page, click **Accept**.

<img width="731" height="574" alt="Screenshot 2025-12-30 132538" src="https://github.com/user-attachments/assets/e4936820-e271-480d-acff-8a3c6a50f2c2" />

Select** Disk 0 Unallocated Space** and click **Next**. 

<img width="732" height="576" alt="Screenshot 2025-12-30 132657" src="https://github.com/user-attachments/assets/3a49e5df-6f50-488f-8235-d61460426273" />

Click **Install **to begin the install.

<img width="725" height="568" alt="Screenshot 2025-12-30 132719" src="https://github.com/user-attachments/assets/caf2d055-b552-42e0-979d-bec46378988f" />

After a while, you will begin the Windows setup.
Select a country and click **Yes**.

<img width="969" height="740" alt="Screenshot 2025-12-30 135653" src="https://github.com/user-attachments/assets/2c1f911d-00d9-420b-9144-adfa83e06d2a" />

Select the keyboard layout that you want to use and click **Yes**.

<img width="949" height="719" alt="Screenshot 2025-12-30 135728" src="https://github.com/user-attachments/assets/1719caa5-9cf9-423f-8187-b5664a4213b5" />

Click **Skip **when prompted to add a second keyboard layout.

<img width="952" height="725" alt="Screenshot 2025-12-30 135752" src="https://github.com/user-attachments/assets/c73cc842-a8fe-4916-b16d-cf30a1579ba6" />

Name your VM and click **Next**.

<img width="970" height="755" alt="Screenshot 2025-12-30 140101" src="https://github.com/user-attachments/assets/4241c9ac-c890-4de8-b85d-6bf3c6569593" />

**IMPORTANT**: When asked how you want to set up this device choose **Set up for work or school** and click **Next **(This option will allow you to use a local account instead of a Microsoft account).

<img width="958" height="721" alt="Screenshot 2025-12-30 140254" src="https://github.com/user-attachments/assets/a73fa99e-7ccc-4219-af1e-83b36b6a3a74" />

Leave the Sign in box empty and click the **Sign-in options** link.

<img width="794" height="575" alt="Screenshot 2025-12-30 140400" src="https://github.com/user-attachments/assets/b94c213a-9a84-47e4-9dc6-1211660a2c82" />

Click **Domain join** instead.

<img width="928" height="673" alt="Screenshot 2025-12-30 140430" src="https://github.com/user-attachments/assets/5e513c2c-fdbf-4ec6-830b-268e61ff4b71" />

Enter the name that you want to use for your administrator account and click **Next**.

<img width="924" height="662" alt="Screenshot 2025-12-30 140513" src="https://github.com/user-attachments/assets/ecd17f72-cfc5-4b22-9d9e-923b7a011a4b" />

Create a password for this account and click **Next**, then confirm the password and click **Next**.

<img width="930" height="654" alt="Screenshot 2025-12-30 140553" src="https://github.com/user-attachments/assets/a39ff6b4-3e08-4ec5-9a0b-a9cf7352a145" />

You must create answers to 3 security questions for your account, but they can be anything (they don't need to be real answers in this case) because this is a test environment and you can just recreate the VM if you forget the password. Select a question, answer it and click **Next**.

<img width="918" height="664" alt="Screenshot 2025-12-30 140715" src="https://github.com/user-attachments/assets/bd6591eb-89cf-4d97-b252-0c01ad0eea29" />

Change the privacy settings for the device to **No **to disable data collecting for all options and click **Accept**. 

<img width="925" height="671" alt="Screenshot 2025-12-30 140832" src="https://github.com/user-attachments/assets/9b3895f0-6ecd-47bd-8cd1-9a5ffce80979" />
 
Wait for the install to finish and log in as the account you created.

Once you are logged in, click the **VM** menu in VMWare Workstation and click **Install VMWare Tools...**

<img width="882" height="715" alt="Screenshot 2025-12-31 092317" src="https://github.com/user-attachments/assets/0eb721ba-73c0-4a8c-848f-7549997433e7" />

On the VM, Open **File explorer** and click **DVD Drive (D:) VMware Tools**.  Open **setup**.exe.

<img width="789" height="592" alt="Screenshot 2025-12-31 092413" src="https://github.com/user-attachments/assets/bfb910ee-04b7-447b-ba86-01b2652a2b18" />

Install VMWare Tools accepting all of the defaults.

<img width="495" height="391" alt="Screenshot 2025-12-31 092545" src="https://github.com/user-attachments/assets/8a1d3cba-4b58-43e5-bf3c-6e562050e55d" />
 
Click **Finish **and then click **Yes **to Restart the VM.

<img width="498" height="396" alt="Screenshot 2025-12-31 092749" src="https://github.com/user-attachments/assets/c5504d00-cdb6-4552-ab32-4a36811ac0fb" /> 
<img width="362" height="172" alt="Screenshot 2025-12-31 092825" src="https://github.com/user-attachments/assets/0f47f5d5-e0db-480c-9429-f25233c9335f" />

Optional: Set power options to not sleep
This is not required, but it can keep the VM from falling asleep while you have to walk away from your computer or you are busy researching something.  This is not recommended to do with a physical computer in a shared space.

Click **Windows Start**, type **Choose a power plan** and press **Enter** to open the Power Options.

<img width="772" height="726" alt="Screenshot 2026-01-02 090044" src="https://github.com/user-attachments/assets/13d29b82-c359-43fb-af96-306a720d78d5" />

**Balanced (recommended)** should be selected, click the **Change plan settings** link next to it.

<img width="1131" height="600" alt="Screenshot 2026-01-02 090123" src="https://github.com/user-attachments/assets/5b5ee4e5-1988-46fa-9b45-0b598daf7300" />

Change the **Turn off display** and **Put the computer to sleep** settings to **Never **and click **Save changes**.

<img width="1127" height="599" alt="Screenshot 2026-01-02 090157" src="https://github.com/user-attachments/assets/44573a30-5a47-4454-9e7d-2da65966d6e6" />
