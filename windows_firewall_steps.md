# Windows Firewall Configuration Steps

## Step 1 – Open Windows Firewall Management
1. Press **Win + R**.
2. Type `wf.msc` and press **Enter**.
3. This opens **Windows Defender Firewall with Advanced Security**.

📸 **Screenshot**: Main screen showing "Inbound Rules" on the left.

---

## Step 2 – View Current Rules
1. In the left panel, click **Inbound Rules**.
2. Scroll and note existing entries.

📸 **Screenshot**: List of inbound rules before changes.  
📄 **Text Export**: See `firewall_rules_before.txt` for the complete list before changes.  
Export command used:
```powershell
netsh advfirewall firewall show rule name=all > firewall_rules_before.txt
