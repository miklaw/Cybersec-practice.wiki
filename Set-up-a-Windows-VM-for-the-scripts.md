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


