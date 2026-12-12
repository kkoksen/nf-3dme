# Installing nf-3dme

## Before you start

- A FiveM server (FXServer) for GTA V
- No framework and no dependencies

Start every required resource **before** `nf-3dme` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf-3dme` folder into your server's `resources` folder. Do not rename it.
3. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf-3dme
   ```
4. If another resource already registers `/me` and `/do`, turn command registration off in `config.lua` and call the export from that resource.
5. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf-3dme` and the requirements are running.

[Back to the overview](../README.md)
