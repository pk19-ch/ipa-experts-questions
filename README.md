# Tectonic template for Visual Studio Code with a Dev Container

This is an opinionated template to give you a kick start into writing a LaTeX document with Tectonic and Visual Studio Code. It includes batteries:

- Preconfigured KOMAScript `scrreprt` document class
- Github Actions with [setup-tectonic](https://github.com/WtfJoke/setup-tectonic) action

## Getting started

 1. Clone this repository
 2. Open it in Visual Studio Code while having [Remote Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) installed and Docker running
 3. Click on left bottom corner  ![open remote window](doc/OpenRemoteWindow.PNG) "Open remote window"
 4. Open Folder in Container ![open folder in container](doc/OpenFolder.PNG)</br>wait until the container is running
 5. Go to the terminal ![terminal](doc/terminal.PNG)
 6. Type Tectonic command to build ![build](doc/build.PNG)
 7. See result in build/default folder ![result](doc/result.PNG)
 8. Click on left bottom corner  ![open remote window](doc/OpenRemoteWindow.PNG) "Open remote window"
 9. Close remote connection ![close remote connection](doc/close.PNG)git

## Hint

- If you get an ghcr access error, try to logout from existing connection:

## Version

If you tag your version, next release will be published.

```bash
git tag -a v2027.1 -m "First 2027 Release"
git push origin v2027.1
```

``` 
 docker logout ghcr.io
```