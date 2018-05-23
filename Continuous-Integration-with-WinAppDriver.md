
### Setting up a custom agent to be used for UI Automation 
WinAppDriver integration on Visual Studio Team Services (VSTS) requires deploying a custom agent on a Windows 10 based machine. This can be an Azure VM or your own personal computer. Setting up the agent on your target-machine will allow that machine to be used by VSTS to build, deploy, and run your solutions with WinAppDriver UI automation. 

Before setting up the agent on your **Azure VM**, ensure the following prerequisites are met: 
- Machine is running **Windows 10 (Home, Professional, or Server 2016)**.
- WinAppDriver (**V1.0+**) has been installed. 
- Visual Studio 2017 installed with **VS Unit Tests** added. 

Once met, complete the following steps to configure the agent:  
1. **Preparing Permissions**
   * You will first have to authenticate the agent with your VSTS personal access token (PAT). Detailed instructions can be found [here](https://docs.microsoft.com/en-us/vsts/build-release/actions/agents/v2-windows?view=vsts). 
     * PAT can be created from security panel, found on the following address: 
     ```c# 
     https://{your_server}.visualstudio.com/_details/security/tokens
     ```
     * Make sure to save the PAT somewhere secure and accessible. 
2. **Downloading agent**
   * On your target machine, download the agent as outlined below. Detailed instructions found [here](https://docs.microsoft.com/en-us/vsts/build-release/actions/agents/v2-windows?view=vsts). 
      * For VSTS, use the following address (this will require advanced user privileges):
     ```c# 
     https://{your_server}.visualstudio.com/_admin/_AgentPool?_a=roles
     ``` 
      * Press the Download agent button and have **Windows** selected as operating system.   
      * Once downloaded, you can now begin to configure the agent. 

3. **Configuring the Agent** 
   * Run **config.cmd** to initiate configuration on your target-machine. 
   * Enter **“N”** when asked to run agent as service -- this will set the agent to *interactive mode*.
   * It is recommended to **enable** auto-startup when prompted by the config tool. 

For further instructions in deploying a VSTS agent, please refer to the official documentation [here](https://docs.microsoft.com/en-us/vsts/build-release/actions/agents/v2-windows?view=vsts).

Once the agent is fully configured and ready to go, it can be used for the Build or VSTS release pipleines integrating with UI Automation testing. 

### Setting up the 'UI Automation Test' Phase 
The scope of this Wiki is currently limited to only setting up the WinAppDriver UI Automation phase. For additional information on deploying builds on VSTS, please refer to this [article](https://docs.microsoft.com/en-us/appcenter/distribution/vsts-deploy).

Now that the Agent has been created, the next step is setting up your VSTS pipeline. Inside our build definition, we create a new phase to handle our WinAppDriver UI Automation. This test phase will follow the tasks as outlined in the following build phase snippet - 

<p align="center"><img src="https://github.com/hassanuz/Sandbox/blob/master/snippets/2_pre.png?raw=true" width="300" align="middle"></p>

1. Since we’re using a repository with only UI Tests, we decided to create our build pipeline from start using our [UWPControls](https://github.com/Microsoft/WinAppDriver/tree/master/Tests/UWPControls) test sample. 
    <p align="left"><img src="https://github.com/hassanuz/Sandbox/blob/master/snippets/2_1.png?raw=true" 
    width="700" align="middle"></p>

2. The .NET Desktop schema serves as a sufficient template for getting started with deploying WAD through a build pipeline.
    <p align="left"><img src="https://github.com/hassanuz/Sandbox/blob/master/snippets/2_2.png?raw=true" 
    width="650" align="middle"></p>

3. Once created, your UIA Automation Phase should look like the following screenshot.
  <p align="center"><img src="https://github.com/hassanuz/Sandbox/blob/master/snippets/2_3.png?raw=true" 
    width="400" align="middle"></p>

4. Ensure that your interactive Azure VM agent is selected on your Agent Queue as seen below. <p style="text-align:center;"><img src="https://github.com/hassanuz/Sandbox/blob/master/snippets/2_4.png?raw=true" width="900" align="middle"></p>

5. It is recommended to use a PowerShell script to automate the launch of WinAppDriver every time the pipeline is entered.  We used the following inline script method 
     ```shell
     Start-Process -FilePath "C:\Program Files (x86)\Windows Application Driver\WinAppDriver.exe"
     ```

6. Declare Test Assemblies – VsTest task, ensure you have the proper test assemblies declared. Since our build is producing our VS Test cases in the UWPControls.dll, we point towards that. 
![](https://github.com/hassanuz/Sandbox/blob/master/snippets/2_6.png?raw=true&s=80)
7. Ensure correct Agent is declared in the Agent Queue, and **queue** your pipeline! 
    <p align="center"><img src="https://github.com/hassanuz/Sandbox/blob/master/snippets/2_7.png?raw=true" 
   width="300" align="middle"></p>
Once queued, your agent should initiate build process and execute the WinAppDriver unit tests. 