# TTP1: Machetes’ local Guest enable/ guest login of wks01 (T1078.001/T1615)

1. Use “Activate Guest Account” ability in CALDERA, add to machetettp1 adversary: “Account manipulation”
<br>![image](https://user-images.githubusercontent.com/71150744/235331791-8d031d2a-0304-45bd-a3a1-ff1bb94665e2.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235331800-8a557a6e-4b39-4a23-953d-9827c6c29b37.png)

💡Cmd command it executes:
<br>![image](https://user-images.githubusercontent.com/71150744/235331805-39ac70a0-42b4-4f71-8ac9-35f028e3b06c.png)

2. Now the Guest account is enabled. However, there is still a local security policy preventing us from logging in with Guest. We created a custom ability in CALDERA that exports the local security policy, remvoes Guest from the "SEDenyInteractiveLogon" policy, and writes the policy change. 
<br>![image](https://user-images.githubusercontent.com/71150744/235331812-05a98524-d75d-41d9-8408-2e9060dadf5d.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235331825-d96a75bc-5d54-4edd-b22c-f30de05889c3.png)

💡Powershell command this tactic executes (The script we used was partially made by ChatGPT, but we were able to change it up to meet our needs. We specifically changed the filename, the replacement constraints, and we removed some extra options that were not needed):
<br>![image](https://user-images.githubusercontent.com/71150744/235331834-55e74ad0-d138-4bf4-bb08-f8442ed23824.png)

3. Now that both abilities have been created & added to our adversary, we must create a new operation. We name it and choose the "Machete_TTP1" adversary. Then we start the operation.
<br>![image](https://user-images.githubusercontent.com/71150744/235331850-011b954d-2e93-4091-a9ae-d2cb90c7399a.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235331874-0477c176-d5df-4388-addc-e378716ede97.png)


4. Once we see success, login with Guest, open task manager, click any running process open file location, from there can browse files and run cmd.exe
<br>![image](https://user-images.githubusercontent.com/71150744/235331887-47fefc8f-2c8a-4125-aad8-1994bb7275d4.png) 
![image](https://user-images.githubusercontent.com/71150744/235331901-9e411464-3f23-4f3e-9c15-60dc920a8986.png)

![image](https://user-images.githubusercontent.com/71150744/235331926-f6ed098f-d7b9-4425-a570-d4617ead1838.png)

![image](https://user-images.githubusercontent.com/71150744/235331920-6517c307-60b1-4617-9138-590d9d58927a.png)
<br>💡We were having issues with the Guest account, so we had to open Explorer via Task Manager. We need to investigate why these issues were occuring (permissions missing possibly).

### Wazuh

1. Wazuh capture of TTP1 happening:
<br>![image](https://user-images.githubusercontent.com/71150744/235331955-a4b63c4e-7a01-44b8-b432-a43364ca301a.png)
<br>![image](https://user-images.githubusercontent.com/71150744/235331966-4581477d-baf4-4fce-b82f-45040ec164ac.png)

# TTP2: Masquerading: Match Legitimate Name or Location (T1036.005)

1. Put script on github, originally CALDERA provided one liner that wouldn't run, we changed it to a script and it did run, had CALDERA run script through an invoke-webrequest command instead
<br> script: https://github.com/JoeyTaubert/SEC-350-Threat-Hunting/blob/main/machete-masquerede.ps1
<br> ![image](https://user-images.githubusercontent.com/71150667/235414397-77520114-5c38-4797-b93f-db22cc00cfc4.png)
<br> ![image](https://user-images.githubusercontent.com/71150667/235414464-54dfa01a-5d48-4431-bd66-ecc83e9e735f.png)



2. Invokes webrequest, running script. Adds and executes a fake svc.exe host, hypothetically could run malicous code, in our case it just runs a fake command line which causes cmd to popup real quick (shown in video)
<br> ![image](https://user-images.githubusercontent.com/71150667/235415002-6aa39f12-6fb4-41e3-9f88-b2b19ce70fa4.png)
<br> ![image](https://user-images.githubusercontent.com/71150667/235415110-467ae56e-9aba-4aab-a6b2-1a44c3c6a51a.png)

### Wazuh

1. Edit the `C:\Program Files(x86)\ossec-agent\ossec.conf` on the agent to include the following line:
<br>`<directories check_all="yes" report_changes="yes" realtime="yes">C:\Windows\Temp</directories>`

💡We also edited the `<frequency></frequency>` to 60. This will enable file integrity monitoring checks every 60 seconds in the Temp directory.
<br>Reference: [wazuh.com](https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html)

2. Restart the WazuhSvc service on the Windows agent
<br><code>NET STOP WazuhSvc</code>
<br><code>NET START WazuhSvc</code>

3. Run the CALDERA emulation to masquerade a malicious file as <code>svchost.exe</code>


4. Find the associated log entry in Wazuh
<br>![image](https://user-images.githubusercontent.com/71150667/235416872-6b2ae918-eec0-45d0-a78f-388e9acf3b6d.png)
<br>![image](https://user-images.githubusercontent.com/71150667/235416803-b6c7146d-3782-4139-83c5-a28fded1a4af.png)

# TTP3: Activating NoDesktop Group policy via registry edit (T1112)

1. Use T1112 ability which modifies the registry of the current logged in user and removes the icons from that users desktop
<br> ![image](https://user-images.githubusercontent.com/71150667/235415844-27be0689-bfd2-4427-9d41-ae4a162cba55.png)
<br> ![image](https://user-images.githubusercontent.com/71150667/235415903-ef47008e-88ab-4daa-ad69-70f9848a1293.png)
<br> ![image](https://user-images.githubusercontent.com/71150667/235416103-b2981e7d-97e6-4d67-a852-f900f8e7c5ef.png)

2. In order for policy to apply either a computer restart needs to occur or what we found is restarting explorer.exe via task manager or command line also applies the policies
<br> ![image](https://user-images.githubusercontent.com/71150667/235415968-7c4aed9d-49ae-4bae-b3e4-5c65c02a5e02.png)
<br> ![image](https://user-images.githubusercontent.com/71150667/235416001-6393c774-e034-4887-9149-8dd82530cbb7.png)

3. Run CALDERA operation with both registry edit TTP and the malicious cmdlet restarting explorer.exe automatically, after which the user wont have any desktop icons which is something malware might do or an attacker might do to scare the target
<br> ![image](https://user-images.githubusercontent.com/71150667/235416177-7610dd2e-74ed-438c-b1a0-9ef5ddf7d205.png)
<br> cleanup: ![image](https://user-images.githubusercontent.com/71150667/235416207-ce6d8776-d500-4e72-a2d4-dd9004c05711.png)

### Wazuh

1. Wazuh Detection: no registry alert, but we do have an alert for explorer.exe being restarted with the wazuh alert being "The Shell stopped unexpectedly" which is definitley suspicous and a reason for investigation into why explorer.exe is being restarted
![image](https://user-images.githubusercontent.com/71150667/235416358-edaa51e0-717d-43b6-8561-5b97b875b08c.png)
💡There is a way for `syscheck` to monitor registry keys by defining the registry key in `ossec.conf` on the agent. However, we were not able to get this to function properly after a couple hours of troubleshooting. 
