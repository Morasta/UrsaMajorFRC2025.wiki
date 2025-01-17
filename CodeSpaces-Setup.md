1. Navigate to the main repo page: https://github.com/Morasta/UrsaMajorFRC2025
1. Using the dropdown in the upper left, change the current branch to `devel`
1. Open Code --> CodeSpaces --> Click on the + icon to create a new codespace
1. Follow the prompts to clone into the codespace
1. Once setup is finished, in the root, create a folder named `.devcontainer`
1. Within the new `.devcontainer` folder, create a new file named `devcontainer.json`
1. Put the following in `devcontainer.json`:
    1. ```JSON
       {
          "image": "mcr.microsoft.com/devcontainers/universal:2",
          "postCreateCommand": "cd /opt && wget 'https://github.com/wpilibsuite/vscode-wpilib/releases/download/v2025.1.1/vscode-wpilib-2025.1.1.vsix'",
          "features": {},
          "customizations": {
              "vscode": {
              "extensions": ["/opt/vscode-wpilib-2025.1.1.vsix","vscjava.vscode-java-pack","vscjava.vscode-gradle"]
              }
          }
       }
       ```
1. VSCode will ask to reload the space, click yes and wait. It will need to download many things which will take several minutes.
1. Complete set up as normal

**Remember to stop the codespace when finished to avoid wasting compute time!**