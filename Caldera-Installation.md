Reference: https://caldera.readthedocs.io/en/latest/Installing-CALDERA.html

# Installation
1. git clone https://github.com/mitre/caldera.git --recursive
2. cd caldera
3. pip3install -r requirements.txt
4. python3 server.py --insecure
<br>💡 We needed to install python3 and python3-pip 
<br>💡 Find password for red in caldera/conf/local.yml

Username: red 
<br>Password: Q6h4wlvAdtnjqmcaB5UpZOusKQunS2agMoN_RxNMdCw

# Agent Install

Agent install is earily similar to wazuh, you click deploy an agent, choose which OS your agent is on, choose which type of caldera to install (sandcat) and configure the agents contact to be the c2 server (deployer) which we managed to be mgmt01 (172.16.150.10) <br>
Reference: https://readthedocs.org/projects/caldera/downloads/pdf/latest/

1. turn off windows antivirus

# TTP 1 masquereding built in system executable

`Add-Type -TypeDefinition @'` <br>
`public class Test {` <br>
    `public static void Main(string[] args) {` <br>
        `System.Console.WriteLine("tweet, tweet");` <br>
    `}` <br>
`}` <br>
`'@ -OutputAssembly "$Env:windir\Temp\svchost.exe"` <br>
`Start-Process -FilePath "$Env:windir\Temp\svchost.exe"` 