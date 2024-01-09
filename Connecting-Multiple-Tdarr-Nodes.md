## This guide will explain how to connect multiple Tdarr nodes, including those on different systems.

1. Navigate to the config of the node that you want to connect to your server.
This can be found by entering the top folder of your Tdarr install and navigating to `configs > Tdarr_Node_Config.json`
Examples:
Windows: `C:\Users\strou\Desktop\Tdarr_Updater\configs\Tdarr_Node_Config.json`
Proxmox: `/opt/tdarr/configs/Tdarr_Node_Config.json`

2. Open the .json file
It'll look something like this:
`{
  "nodeName": "odd-osprey",
  serverIP": "0.0.0.0",
  "serverPort": "8266",
  "handbrakePath": "",
  "ffmpegPath": "",
  "mkvpropeditPath": "",
  "pathTranslators": [
    {
      "server": "",
      "node": ""
    }
  ],
  "logLevel": "INFO",
  "priority": -1,
  "cronPluginUpdate": ""
}`

3. Replace the serverIP with the IP address of the server that you want to connect to.

4. If you've changed your server port number, adjust according.
Do not get confused with the UI port.
By default the server port is 8266 and the UI port is 8265

5. Now we need to adjust the pathTranslators. This is used to translate how the server sees a path compared to how your node sees the path.
In the server field, put the path that the server uses to access a library.
In the node field, put the path that the node uses to access a library.
Below is an example of my Windows node, connecting to an external server on a Proxmox server.
`{
  "nodeName": "Windows PC",
  "serverIP": "192.168.1.118",
  "serverPort": "8266",
  "handbrakePath": "",
  "ffmpegPath": "",
  "mkvpropeditPath": "",
  "pathTranslators": [
    {
      "server": "/media/nas4tb/Movies",
      "node": "//192.168.1.11/Public/Movies"
    },
    {
      "server": "/media/nas6tb/Shared TV Shows",
      "node": "//192.168.1.12/Public/Shared TV Shows"
    },
    {
      "server": "/media/nas4tb/transcode",
      "node": "//192.168.1.11/Public/transcode"
    }
  ],
  "logLevel": "INFO",
  "priority": -1,
  "cronPluginUpdate": ""
}`

6. Once the changes have been saved, reboot the affect Tdarr servers and nodes.

Optional: Change the nodeName to something that makes sense.

![image](https://github.com/creeddiscord/proxmox/assets/111181956/5ed03d36-bcb2-49f6-9886-a9df6a7dde2e)
