# Octra node on a Windows PC (WSL2)

**Do Step 0 first.** Most home connections cannot host a validator, and Step 0 tells you in
two minutes. Everything after it assumes you passed.

---

## Step 0: Can your connection host a validator? (2 minutes)

A validator has to be **reachable from outside**. Many home connections share one public
address between many customers, so nothing from the Internet can reach you, and no router
setting fixes it.

**The test.** Open your router's admin page and find the WAN / Internet address it shows.
Then, in PowerShell:

```powershell
curl.exe https://api.ipify.org
```

(`curl.exe`, not `curl`: in the older Windows PowerShell, plain `curl` is a different
command.)

**Compare the two numbers:**

| Result | Meaning |
|---|---|
| **They match** | Good. Continue to Step 1. |
| **They differ** | You cannot host a validator on this connection. See below. |
| Router shows `100.64.x.x` to `100.127.x.x` | Same thing. You cannot host a validator. |

### If they differ

Three options:

1. **Rent a small server** → [vps.md](vps.md). This is what I did, and it is much less
   work than fighting your connection.
2. **Ask your provider for a public IP address.** Many sell one as an add-on. Ask
   specifically for a *public, dedicated* address: a "static" one that is still shared
   does not help.
3. **Run without validating.** The node still works and still follows the chain, it just
   never votes and never earns. Skip Step 6, and in Step 7 skip vps.md Steps 12 to 14.

Do not bother with port forwarding, UPnP, or dynamic DNS. They cannot deliver a packet
that never arrives.

---

## Step 1: Install WSL2

```powershell
wsl --install -d Ubuntu-24.04 --no-launch
```

---

## Step 2: Move it to a disk with room (skip if C: has 150+ GB free)

```powershell
wsl --shutdown
wsl --manage Ubuntu-24.04 --move D:\WSL\Ubuntu-24.04
```

**Note:** `wsl --shutdown` also stops Docker Desktop if you use it.

---

## Step 3: Turn on systemd and give it memory

Open Ubuntu and edit `/etc/wsl.conf`:

```bash
sudo tee /etc/wsl.conf > /dev/null <<'EOF'
[boot]
systemd=true

[interop]
appendWindowsPath=false
EOF
```

Back in PowerShell, give WSL enough memory. By default it gets only half of your PC's RAM:
on a 16 GB PC that is 8 GB, less than the node uses
([numbers](reference.md#numbers-i-measured)). Your PC needs at least 16 GB.

```powershell
Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value "[wsl2]`nmemory=12GB`nswap=8GB"
wsl --shutdown
```

This replaces any `.wslconfig` you already had. If you had one, add those two lines under
`[wsl2]` by hand instead.

Reopen Ubuntu and check:

```bash
ps -p 1 -o comm=
free -h
```

**You should see:** `systemd`, then a `Swap` line of `8.0Gi` and `Mem` around 11 to 12 Gi.

If the first line says anything else, stop: nothing below will work.

---

## Step 4: Install the node

From here it is **the same as the server guide**. Do
**[vps.md Steps 5 to 11](vps.md#step-5-download-the-node)**, then come back here.

Four differences for a home machine:

- **Skip Step 4 (firewall)** in that guide: on Windows the firewall is handled in Step 6
  below.
- In **Step 9**, use your public address for `--advertise`, or a dynamic DNS name if your
  address changes. Not your `192.168.x.x`.
- Open a root shell first with `sudo -s` and paste the commands as they are. Putting `sudo`
  in front of each line does not work for `cd`, for the variables in Step 9, or for the
  lines that write a file with `>` or `tee`. Use `-s`, not `-i`: `sudo -i` opens a login
  session, the same trap as the next point.
- **Wherever that guide or reference.md says `sudo -iu octra`, type `sudo -H -u octra`
  instead**, including inside the `octra` shortcut of Step 7. On WSL the `-iu` form can
  kill the node. ([why](reference.md#wsl-keeps-shutting-the-distro-down))

---

## Step 5: Keep the distro awake

Windows shuts a WSL distro down when no Windows program is holding it open. Your node then
looks like it is crash-looping when it is not.

```powershell
Start-Process -WindowStyle Hidden wsl.exe -ArgumentList '-d','Ubuntu-24.04','-u','root','--','sleep','infinity'
```

Also run this once inside Ubuntu:

```bash
sudo loginctl enable-linger octra
```

**This does not survive a reboot.** To make it permanent, add the PowerShell line above as
a Task Scheduler task that runs at logon. ([details](reference.md#wsl-keeps-shutting-the-distro-down))

---

## Step 6: Open the ports (validators only)

Four things must all be right. Skip this entirely if you are not validating.

**1. Windows must pass the port on to WSL.** I used a portproxy. In PowerShell as
administrator:

```powershell
$wslip = (wsl.exe -d Ubuntu-24.04 -u root -- hostname -I).Trim().Split(' ')[0]
netsh interface portproxy add v4tov4 listenport=19000 listenaddress=0.0.0.0 connectport=19000 connectaddress=$wslip
```

WSL gets a new address whenever it restarts (a Windows reboot or `wsl --shutdown`), so these
two lines have to run again each time. I put them, with the Step 5 line, in a small `.ps1`
file that a logon task runs with "Run with highest privileges" ticked: `netsh` needs
administrator rights. My connection turned out to be CGNAT (Step 0), so I never saw a
connection arrive through the portproxy.

The other way is `networkingMode=mirrored` under `[wsl2]` in the `.wslconfig` from Step 3
(then `wsl --shutdown`). The WSL docs say that in that mode a second firewall blocks
incoming connections by default, so open 19000 there too:

```powershell
New-NetFirewallHyperVRule -Name Octra19000 -DisplayName "Octra 19000" -Direction Inbound -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -Protocol TCP -LocalPorts 19000
```

I did not try the mirrored way either.

**2. Windows Firewall must allow it.** Create an inbound TCP rule for **19000**,
and set the profile to **Any**:

```powershell
New-NetFirewallRule -DisplayName "Octra 19000" -Direction Inbound -Protocol TCP -LocalPort 19000 -Action Allow -Profile Any
```

**3. Your router must forward port 19000** to this PC. Look for **port forwarding** or
**virtual servers**.

> **Do not use "port triggering".** It is a different feature that will not work here, and
> it usually sits right next to the one you want.

**4. Reserve this PC's address in your router's DHCP settings**, or the rule will point at
the wrong machine after a reboot.

**Never forward port 8080.**

---

## Step 7: Finish

Now do **[vps.md Steps 12 to 16](vps.md#step-12-check-you-are-reachable)**: check you are
reachable, get tokens, enrol, make it survive, keep it updated. Work in a root shell again
(`sudo -s`), as in Step 4. Not validating? Do only Steps 15 and 16.

At home, run the Step 12 test from outside your network, for example from a friend's
machine or an online open port checker. Many routers cannot reach their own public address
from inside, so a test from your own network proves nothing.

Step 15 (making it survive) applies to your PC too, with `sudo -H -u octra` in place of
`sudo -iu octra`, as in Step 4. For its reboot test, restart Windows instead of running
`systemctl reboot`, log in, and check that the logon task brought back the keepalive and
the portproxy (`netsh interface portproxy show v4tov4`) before `octra stat.sh`.

---

## Everyday commands

```bash
octra stat.sh            # how is it doing
octra enroll.sh status   # bond and validator state
octra upgrade.sh         # is there an update
```

---

## Something looks wrong?

**[reference.md](reference.md)** has a symptom table, including the two WSL-specific traps
that make a healthy node look broken.
