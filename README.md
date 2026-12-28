# ACARS Plugins

X-Plane plugin for the Delta Virtual Airlines and Air France Virtual ACARS client. It connects X-Plane to ACARS so that your flights can be tracked and logged.

**[Download the latest version](https://github.com/Global-Virtual-Airlines-Group/ACARS-Plugins/releases/latest)**

## Requirements

| | |
|---|---|
| **X-Plane** | X-Plane 12 (12.05 or later), 11 (11.20 or later) or 10 (10.48 or later, 64-bit) |
| **Windows** | 64-bit |
| **macOS** | 10.15 (Catalina) or later, on Intel or Apple Silicon |
| **Linux** | Ubuntu 20.04 or later, or an equivalent distribution, on a 64-bit Intel or AMD processor |
| **ACARS client** | Runs on Windows. If X-Plane is on a Mac or Linux computer, you need the client on a Windows PC on the same network |

## Install

1. Quit X-Plane.
2. Download `GVA_ACARS-XPlane.zip` from the [latest release](https://github.com/Global-Virtual-Airlines-Group/ACARS-Plugins/releases/latest) and unzip it.
3. Open your X-Plane folder, then `Resources`, then `plugins`. If there is already a `GVA_ACARS` folder there, delete it.
4. Move the new `GVA_ACARS` folder into `plugins`.
5. On a Mac, follow the steps below before you start X-Plane.

The same download works on Windows, macOS and Linux. When you are done, the files should look like this:

```
X-Plane/
  Resources/
    plugins/
      GVA_ACARS/
        64/
          lin.xpl
          mac.xpl
          win.xpl
```

### Extra step on macOS

The plugin is not notarized by Apple, so macOS may block it. To allow it:

1. Open **Terminal**.
2. Type the following, with a space at the end, but do not press Return yet:
   ```
   xattr -dr com.apple.quarantine
   ```
3. Drag the `GVA_ACARS` folder from `plugins` into the Terminal window.
4. Press Return.

Only do this for a copy that you downloaded from this page.

## Connect ACARS to X-Plane

**On the same PC:** start X-Plane, then ACARS. No setup is needed.

**On a different computer:** in the ACARS client, open **ACARS Configuration** and find **Simulator Settings**. In **Host Name**, enter the name or IP address of the computer running X-Plane. Both computers need to be on the same network. If your computer asks whether X-Plane may accept incoming connections, allow it. On Linux, you may need to allow the port in your firewall yourself. The plugin uses TCP port 15560.

Do not forward this port on your router or open it to the internet.

## Troubleshooting

**Check that the plugin loaded.** In X-Plane, open the Plugin Admin window from the **Plugins** menu and look for `GVA_ACARS`.

**Look in the log.** Open `Log.txt` in your X-Plane folder and search for `P/GVA`. Every line from the plugin starts with the time and `P/GVA`.

| Problem | Try this |
|---|---|
| `GVA_ACARS` is not listed | Check the folder layout above. On a Mac, repeat the extra step |
| It is listed, but ACARS will not connect | Check **Host Name** in the client's Simulator Settings, and that a firewall is not blocking port 15560 |
| ACARS says that the plugin version is not supported | Install the latest plugin, and update the ACARS client |

## Get help

Contact your airline's ACARS support team. Include:

- your X-Plane version, and whether you use Windows, macOS or Linux
- the plugin version
- your `Log.txt` file

Copyright © 2017-2026 Global Virtual Airlines Group
