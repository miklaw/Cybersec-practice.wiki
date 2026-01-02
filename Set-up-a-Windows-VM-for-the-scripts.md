On your VM,
Note:  You can save the scripts wherever you want to, but C:\Temp is easy to launch scripts from using the command line.
Create a folder named **Temp** on the C: drive.

<img width="1125" height="590" alt="Screenshot 2026-01-02 130756" src="https://github.com/user-attachments/assets/c6b7da7e-0261-47bc-b981-b651de534a9f" />

Download the latest Start.ps1 file from Releases, and copy it to the C:\Temp folder.

<img width="1121" height="589" alt="Screenshot 2026-01-02 131551" src="https://github.com/user-attachments/assets/1da82fda-a54c-4f01-9340-c2bbd711814e" />

Right-click the **Windows Start** and click **Terminal (Admin)**.  Click **Yes **when prompted to allow the User Account Control (UAC) window.

<img width="623" height="618" alt="Screenshot 2026-01-02 131658" src="https://github.com/user-attachments/assets/144f0d2a-a4a6-4f1f-8b3f-fd053032395f" />

At the elevated command prompt type the following command and press Enter:
powershell -Executionpolicy Bypass -File "C:\temp\Start.ps1"
Note: You will see an error about scriptparams.cfg missing, but that is ok because we need to download everything next.

<img width="1111" height="403" alt="Screenshot 2026-01-02 133031" src="https://github.com/user-attachments/assets/dbc5ff10-9a0e-42ed-849b-03a400af8f47" />

Click the **Updates** tab, put checkmarks in all of the boxes and click **Download Selected Updates**.

<img width="589" height="536" alt="Screenshot 2026-01-02 133716" src="https://github.com/user-attachments/assets/f530887d-0ce7-417e-b352-b5561ea55c41" />

The zip files that are being downloaded can take a while to download (Programs and Malware are quite large). The Cybersecurity Training Dashboard may appear to be non-responsive for several minutes, but just be patient and wait for and Update Complete popup.  Click **OK**.

<img width="581" height="573" alt="Screenshot 2026-01-02 151838" src="https://github.com/user-attachments/assets/2817f915-75ad-487a-a40b-1be3f1dab319" />

Close the Cybersecurity Training Dashboard window and launch the script from the command prompt again.  As long as the command prompt is the active window, you can press the up arrow on your keyboard to bring up the last command typed.  The default config file has been created this time, so you do not see an error in the command prompt window. You will also see items on the Scripts tab if everything.

<img width="1234" height="635" alt="Screenshot 2026-01-02 152644" src="https://github.com/user-attachments/assets/eb7672ee-6ab7-4e76-9b6f-f11a29930876" />

Now create a Desktop shortcut to allow you to run the script.  Right-click the Desktop, point to **New**, and click **Shortcut**.

<img width="479" height="417" alt="Screenshot 2026-01-02 164443" src="https://github.com/user-attachments/assets/dacf9498-1278-4c1e-b409-22c8a0ebd9dc" />

In the **Type the location of the item:** box enter the command below and click **Next**.
powershell.exe -windowstyle hidden -executionpolicy bypass "c:\temp\start.ps1" 

<img width="614" height="451" alt="Screenshot 2026-01-02 170155" src="https://github.com/user-attachments/assets/895d08b2-98cf-4615-91fe-134e1d58381d" />

Name the shortcut and click **Finish**.

<img width="612" height="453" alt="Screenshot 2026-01-02 165013" src="https://github.com/user-attachments/assets/938158ab-9115-4aa8-8910-792407cfe8c9" />

Right-click the shortcut you just created, and click **Properties**.

<img width="362" height="507" alt="Screenshot 2026-01-02 171050" src="https://github.com/user-attachments/assets/b0a3c577-57bd-4e00-956a-576c91b4329a" />

Click the **Advanced **button on the shortcut's Properties.

<img width="402" height="524" alt="Screenshot 2026-01-02 171439" src="https://github.com/user-attachments/assets/278df990-fd09-4891-bbe2-1b5ba4a0849f" />

Place a check in the **Run as administrator** box and click **OK** to close Advanced Properties, then click **OK** to close the shortcut properties.

Your environment is now set up and ready to use, but you should take a snapshot of the virtual machine so that you can easily restore the computer's state to run a new practice session.  Here is how you can start:
In VMWare Workstation, click **VM**, point to **Snapshot**, and click **Take Snapshot**.

<img width="659" height="359" alt="Screenshot 2026-01-02 153541" src="https://github.com/user-attachments/assets/7486f3de-78e9-4f85-a40c-99f38b2a4d61" />

Name your snapshot something that makes sense to you and click **Take Snapshot**.

<img width="371" height="236" alt="Screenshot 2026-01-02 153855" src="https://github.com/user-attachments/assets/a73fb4c6-12ff-486a-bba7-2d7ea11844be" />

You can now use the script to practice, and you can restore to this state by clicking **VM**, point to **Snapshot** and click **Revert to Snapshot**.

<img width="807" height="358" alt="Screenshot 2026-01-02 154357" src="https://github.com/user-attachments/assets/e4d51deb-ce0c-4b62-8935-6186b92fcd3c" />

If you update any scripts using the **Updates** tab, you should create a new snapshot.