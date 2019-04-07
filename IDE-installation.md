## Windows:
1.Go to [vs code download link](https://code.visualstudio.com/Download) and download Setup.

2.Go to extensions (Ctrl+shift+x) search for "platform io" and install this extension.

![](https://github.com/amin-amani/Wroom32/blob/master/doc/1.PNG)

3.Install this extension and wait for installation complete it takes several minutes. 

## Linux:

1. Open terminal (Ctrl+Alt+T) and run command to download Microsoft GPG key:
```
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
```
2. Then install the key via command:

```
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
```
3. Add the VS Code repository to your system by running command:

```
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list'
```

4.update repository

```
 sudo apt update
```
5.install visual studio code with this command:

```
sudo apt install code
```
6. install plateform io extension like before