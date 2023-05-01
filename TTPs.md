# TTP1: Machetes’ local Guest enable/ guest login of wks01 (T1078.001/T1615)

1. Use “Activate Guest Account” ability in caldera, add to machetettp1 adversary: “Account manipulation”
<br>![image](https://user-images.githubusercontent.com/71150744/235331791-8d031d2a-0304-45bd-a3a1-ff1bb94665e2.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235331800-8a557a6e-4b39-4a23-953d-9827c6c29b37.png)

💡Cmd command it executes:
<br>![image](https://user-images.githubusercontent.com/71150744/235331805-39ac70a0-42b4-4f71-8ac9-35f028e3b06c.png)

2. Use “disable “deny guest logon” local security policy ability in caldera, add to machetettp1 adversary mitre id: chat gpt script
<br>![image](https://user-images.githubusercontent.com/71150744/235331812-05a98524-d75d-41d9-8408-2e9060dadf5d.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235331825-d96a75bc-5d54-4edd-b22c-f30de05889c3.png)

💡Powershell command this tactic executes (chatgpt gave us initial script, we changed it from policy.ini to security.cfg and changed the first line and then it disabled the deny guest logon policy:
<br>![image](https://user-images.githubusercontent.com/71150744/235331834-55e74ad0-d138-4bf4-bb08-f8442ed23824.png)

3. Create new operation, name it, choose Machete-ttp1 adversary 
<br>![image](https://user-images.githubusercontent.com/71150744/235331850-011b954d-2e93-4091-a9ae-d2cb90c7399a.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235331874-0477c176-d5df-4388-addc-e378716ede97.png)


4. Login with guest, open task manager, click any running process open file location, from there can browse files and run cmd.exe
<br>![image](https://user-images.githubusercontent.com/71150744/235331887-47fefc8f-2c8a-4125-aad8-1994bb7275d4.png) 
![image](https://user-images.githubusercontent.com/71150744/235331901-9e411464-3f23-4f3e-9c15-60dc920a8986.png)

![image](https://user-images.githubusercontent.com/71150744/235331926-f6ed098f-d7b9-4425-a570-d4617ead1838.png)

![image](https://user-images.githubusercontent.com/71150744/235331920-6517c307-60b1-4617-9138-590d9d58927a.png)


5. Wazuh capture of TTP1 happening:
<br>![image](https://user-images.githubusercontent.com/71150744/235331955-a4b63c4e-7a01-44b8-b432-a43364ca301a.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235331966-4581477d-baf4-4fce-b82f-45040ec164ac.png)

# TTP2: Masquerading: Match Legitimate Name or Location (T1036.005)
1. Edit the C:\Program Files(x86)\ossec-agent\ossec.conf to include the following line:
<br>`<directories check_all="yes" report_changes="yes" realtime="yes">C:\Windows\Temp</directories>`

💡We also edited the `<frequency></frequency>` to 60. This will enable file integrity monitoring checks every 60 seconds in the Temp directory.
<br>Reference: [wazuh.com](https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html)

2. Restart the WazuhSvc service on the Windows Agent
<br><code>NET STOP WazuhSvc</code>
<br><code>NET START WazuhSvc</code>

3. Run the Caldera emulation to masquerade a malicious file as <code>svchost.exe</code>

4. Find the associated log entry in Wazuh
<br>![image](https://user-images.githubusercontent.com/71150744/235389395-8dd4d5a7-3b10-4b7a-b878-4ef9cbbf69fe.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235389362-0d484ddc-4d68-45f9-94d6-2883127fb67c.png)


