- - -
# 1. Disable via GUI

1. Press `Win + R` → type `control firewall.cpl` → press Enter  
   (or search for **Windows Defender Firewall** in the Start menu)
2. In the left pane, click **"Turn Windows Defender Firewall on or off"**
3. Under both:
   - **Private network settings**
   - **Public network settings**
   → Select **"Turn off Windows Defender Firewall"**
4. Click **OK**

- - -
# 2. Disable via PowerShell

```powershell
# Run in an elevated PowerShell (Run as Administrator)
# Set-NetFirewallProfile: Configure Windows Defender Firewall profiles
# -Profile Domain,Public,Private : target all three profiles
# -Enabled False                  : disable the firewall for the specified profiles
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False

# (Re-enable example)
# Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True
```

- - -