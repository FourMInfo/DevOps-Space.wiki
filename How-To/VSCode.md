# How to Configure and Use Microsoft Visual Studio Code

> Microsoft Visual Studio Code is a cross-platform code editor that supports many software languages using a plugin extension architecture. In many ways it’s easier to use and far more responsive than an IDE like IntelliJ. Hence it is an excellent alternative for code editing, testing and deploying.

## How to Set Up Visual Studio Code
_How to Configure VS Code Post-Installation_

### **Step-by-step guide**
1. These steps are usually only necessary for your very first installation, As discussed below there is a sync extension which allows you to copy your setup up from one development machine to another. There are several things which are OS specific and those will be explicitly noted.
2. The following is a list of extensions that are highly recommended:

Link | Description
---|---
[armsnippet][1] | Microsoft Azure Resource Manager (ARM) JSON Template snippets
[Anaconda][43] | Microsoft Anaconda Extension Pack
[Azure App Service][44] | Azure App Service
[Azure CLI Tools][2] | Tools for developing and running commands of the Azure CLI
[Azure Cosmos DB][3] | CosmosDB
[Azure Data Lake Tools][4] | Tools for developing U-SQL projects against Microsoft Azure Data Lake
[Azure Dev Spaces][5] | Azure Event Hub Management
[Azure Functions][6] | Azure Functions
[Azure IoT Toolkit][7] | Interact with Azure IoT Hub, IoT Device Management, IoT Hub Code Snippets
[Azure Resource Manager Snippets][8] | Template language support for Azure Resource Manager JSON files
[Azure Resource Manager Tools][9] | Template language support for Azure Resource Manager JSON files
[Azure Storage][10] |  Azure Storage
[Azure Tools for VS Code][11] | Convenient features for Microsoft Azure developers
[AzureAutomation][12] | Work locally, against Azure Automation subscription
[C/C++][13] | Complete C/C++ language support, including code editing and debugging
[C\#][14] | C# for Visual Studio Code
[Code Runner][15] | Run code snippet or code file for multiple languages
[Git Extension Pack][16] | Popular Visual Studio Code extensions for Git
[Git History][17] | View git log, file or line History
[Git Lens][18] | Visualize code authorship at a glance via Git blame annotations and code lens
[GitHub][19] | Integrates Github and its workflows into VS Code
[gitignore][20] | Add file to .gitignore
[gitignore][21] | Language support for `.gitignore` files
[Haskero][22] | Haskell IDE (this installs the other Haskell Plugins as dependencies
[Haskell Phoityne][23] | Phoityne is a GHCi debug viewer
[Haskell Syntax Highlighting][24] | Adds highlighting support for Haskell 
[hoogle-vscode][25] | Haskell Hoogle search
[JSON Tools][26] | Tools for manipulating JSON
[Jupyter][27] | Data Science with Jupyter
[Kubernetes Support][28] | Code snippets for Kubernetes
[macros][29] | Brings simple, powerful custom macros support to VS Code
[Open in GIthub][30] | Jump to a source code line in Github / Bitbucket / Gitlab / VisualStudio.com
[Project Manager][31] | Easily access and switch between Github projects
[Python][32] | Linting, debugging, Intellisense, code formatting, refactoring, unit tests, snippets, Data Science, PySpark and more
[Scala Language Server][33] | A Scala language server based on Ensime
[Scalafmt][34] | Format Scala code using Scalafmt
[Settings Sync][35] | Synchronize Settings, Snippets, Themes, File Icons, Launch, Keybindings, Workspaces and Extensions Across Multiple Machines Using GitHub Gist.
[VS Team Services][36] | Connect to Team Services and Team Foundation Server and support for [Team Foundation Version Control][37]
[vs-kubernetes][38] | An extension for interacting with the Kubernetes cluster orchestrator 
[vscode-helm][39] | Chart development tools for Kubernetes Helm

3. Edit your **Preferences -\> Settings** to include the following (they will be stored in the file `settings.json`:
	```
	{
	    "window.zoomLevel": 0,
	    "editor.autoIndent": true,
	    "workbench.colorTheme": "Solarized Light",
	    "editor.fontFamily": "Fira Code",
	    "editor.fontSize": 14,
	    "editor.fontLigatures": true,
	    "terminal.integrated.fontFamily": "Fira Code",
	    "terminal.integrated.fontSize": 12,
	    "terminal.integrated.fontLigatures": true,  
	    "macros": {
	        "execCurLn": [
	            "expandLineSelection",
	            "workbench.action.terminal.runSelectedText",
	            "cancelSelection"
	        ]
	    }
	```
4. This is the time to [set up VS Code to work with Git and GitHub][40]. As part of this, you need to define in your settings the git binary. As noted in the instructions, that differs between Mac and Windows.
5. Another setting that differs between Mac and Windows is the terminal integrated shell. On the Mac the default is bash, which is fine, but on Windows you have several options. Choose the one (and only one) you like. The Windows Linux Services’ Bash is a very good option, because then the experience will be most similar across OSes:
	```
	// 64-bit cmd if available, otherwise 32-bit
	//"terminal.integrated.shell.windows": "C:\\Windows\\sysnative\\cmd.exe"
	// 64-bit PowerShell if available, otherwise 32-bit
	//"terminal.integrated.shell.windows": "C:\\Windows\\sysnative\\WindowsPowerShell\\v1.0\\powershell.exe"
	// Git Bash
	//"terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe"
	// Bash on Ubuntu (on Windows)
	"terminal.integrated.shell.windows": "C:\\Windows\\sysnative\\bash.exe"
	```
6. In the settings above a macro is defined which allows you to copy code from the edit screen into the terminal. This is particularly nice for testing code snippets in the Python or Ammonite REPL. To make good use of this you can bind the macro to keys in **Preferences-\>Keyboard Shortcuts**. The definition below defines two—`Ctrl-Enter` for copying the text selected and \```Ctrl-\``` for copying the current line. These are added to the file``keybindings.json`(`keybindingsMac.json\` on a mac):
	```
	[
	    {
	        "key": "ctrl+enter",
	          "command": "workbench.action.terminal.runSelectedText",
	            "when": "editorTextFocus && editorHasSelection"
	    }
	    {
	        "key": "ctrl+enter",
	          "command": "macros.execCurLn",
	            "when": "editorTextFocus && !editorHasSelection"
	    },
	{ "key": "ctrl+`", "command": "workbench.action.terminal.focus"},
	{ "key": "ctrl+`", "command": "workbench.action.focusActiveEditorGroup", "when": "terminalFocus"}
	]
	```
7. One extension listed above that is useful for easy setting up VS code on multiple machines is the `Settings Sync`. This allows you to upload your settings to a private Gist and download it to other machines. If you start this process on a Mac, keep in mind you need to edit the Windows savings each time you re-sync. 
8. To start the sync, open the **Command Palette** (`Function-F1` is quickest way to do that) and choose **Sync: Update/Upload**. The first time you do this it will prompt for your Github `Personal Access Token`which you [need to create][41] when you set up VS Code for Github. If the sync is successful it will show you the `Gist ID`, which you can copy and save. In subsequent update runs, if sync is successful it will show a file `syncSummary.txt` which summarizes what was uploaded. It also contains the `Gist ID`. You can also find that in the VS Settings and of course on Github.
9. On other machines open the **Command Palette** and choose **Sync: Download Settings**. You will be prompted for the `Gist ID` you saved from the previous step.

## Related Links

Link | Description
---|---
[VS Code Doco][42] | Visual Studio Code Documention

[1]:	https://marketplace.visualstudio.com/items?itemName=artofshell.armsnippet
[2]:	https://marketplace.visualstudio.com/items?itemName=ms-vscode.azurecli
[3]:	https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-cosmosdb
[4]:	https://marketplace.visualstudio.com/items?itemName=usqlextpublisher.usql-vscode-ext
[5]:	https://marketplace.visualstudio.com/items?itemName=azuredevspaces.azds
[6]:	https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions
[7]:	https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.azure-iot-toolkit
[8]:	https://marketplace.visualstudio.com/items?itemName=samcogan.arm-snippets
[9]:	https://marketplace.visualstudio.com/items?itemName=msazurermtools.azurerm-vscode-tools
[10]:	https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurestorage
[11]:	https://marketplace.visualstudio.com/items?itemName=bradygaster.azuretoolsforvscode
[12]:	https://marketplace.visualstudio.com/items?itemName=AwesomeAutomationTeam.azureautomation
[13]:	https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools
[14]:	https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp
[15]:	https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner
[16]:	https://marketplace.visualstudio.com/items?itemName=donjayamanne.git-extension-pack
[17]:	https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory
[18]:	https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens
[19]:	https://marketplace.visualstudio.com/items?itemName=KnisterPeter.vscode-github
[20]:	https://marketplace.visualstudio.com/items?itemName=michelemelluso.gitignore
[21]:	https://marketplace.visualstudio.com/items?itemName=codezombiech.gitignore
[22]:	https://marketplace.visualstudio.com/items?itemName=Vans.haskero
[23]:	https://marketplace.visualstudio.com/items?itemName=phoityne.phoityne-vscode
[24]:	https://marketplace.visualstudio.com/items?itemName=justusadam.language-haskell
[25]:	https://marketplace.visualstudio.com/items?itemName=jcanero.hoogle-vscode
[26]:	https://marketplace.visualstudio.com/items?itemName=eriklynd.json-tools
[27]:	https://marketplace.visualstudio.com/items?itemName=donjayamanne.jupyter
[28]:	https://marketplace.visualstudio.com/items?itemName=ipedrazas.kubernetes-snippets
[29]:	https://marketplace.visualstudio.com/items?itemName=geddski.macros
[30]:	https://marketplace.visualstudio.com/items?itemName=ziyasal.vscode-open-in-github
[31]:	https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager
[32]:	https://marketplace.visualstudio.com/items?itemName=donjayamanne.python
[33]:	https://marketplace.visualstudio.com/items?itemName=dragos.scala-lsp
[34]:	https://marketplace.visualstudio.com/items?itemName=gabro.vscode-scalafmt
[35]:	https://marketplace.visualstudio.com/items?itemName=Shan.code-settings-sync
[36]:	https://marketplace.visualstudio.com/items?itemName=ms-vsts.team
[37]:	https://github.com/Microsoft/vsts-vscode/blob/master/TFVC_README.md#quick-start
[38]:	https://marketplace.visualstudio.com/items?itemName=brendandburns.vs-kubernetes
[39]:	https://marketplace.visualstudio.com/items?itemName=technosophos.vscode-helm
[40]:	Git-and-Github
[41]:	Git-and-Github
[42]:	https://code.visualstudio.com/docs
[43]:   https://marketplace.visualstudio.com/items?itemName=ms-python.anaconda-extension-pack
[44]:   https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azureappservice