# Setting Up Swap Memory on Raspberry Pi Zero W

The following steps show how to set up and verify swap memory on Raspberry Pi Zero W.  
Each command is followed by its purpose and additional instructions.

---

### Step 1 — Check Current Swap Status

```bash
free -h
````

**Significance:** Displays total, used, and free memory (RAM and swap) in human-readable format.<br>
**Instruction:** Run this to check your current swap size — usually `100 Mi` by default.

```bash
swapon --show
```

**Significance:** Lists all active swap files or partitions along with their sizes. <br>
**Instruction:** Useful to confirm where the swap file is located (e.g., `/var/swap`). <br>
![Scanned PCB Placeholder](images/memory_monitoring.png)

---

### Step 2 — Edit the Swap Configuration File

```bash
sudo nano /etc/dphys-swapfile
```

**Significance:** Opens the system configuration file that defines swap size and location.<br>
**Instruction:** Find the line:

```
CONF_SWAPSIZE=100
```

Change it to your desired swap size, for example:

```
CONF_SWAPSIZE=1024
```

This sets the swap size to **1024 MB (1 GB)**.
Save and exit using **Ctrl + O**, **Enter**, then **Ctrl + X**.<br>
![Scanned PCB Placeholder](images/configuration.png)

---

### Step 3 — Apply the Changes

```bash
sudo systemctl restart dphys-swapfile
```

**Significance:** Restarts the swap service to apply the new configuration.<br>
**Instruction:** Use this command after editing `/etc/dphys-swapfile` to activate the new swap size.

---

### Step 4 — Verify the New Swap Size

```bash
free -h
```

**Significance:** Confirms the total available swap space after configuration.<br>
**Instruction:** You should now see an increased swap value (e.g., `1.0Gi`).

```bash
swapon --show
```

**Significance:** Verifies that the swap file and size are correctly set.<br>
**Instruction:** Output should display `/var/swap` with the updated size.

---

### Step 5 (Optional) — Manually Reinitialize Swap

```bash
sudo dphys-swapfile swapoff
sudo dphys-swapfile setup
sudo dphys-swapfile swapon
```

**Significance:** Completely disables, regenerates, and re-enables the swap file.<br>
**Instruction:** Run these if the new swap size isn’t reflected after restarting the service.

```bash
free -h
```

**Significance:** Final verification to ensure swap size is applied correctly.

---

### Step 6 (Optional) — Monitor Swap in Real Time

```bash
sudo apt install htop -y
htop
```

**Significance:** Installs and launches a real-time system monitor showing CPU, RAM, and swap usage.<br>
**Instruction:** Observe the swap bar at the top — useful while running OpenCV or other heavy tasks.
![Scanned PCB Placeholder](images/swap_monitoring.png)

---

### Notes

* Swap is stored on the **SD card** and is slower than physical RAM.
* Excessive or constant use of swap can **shorten SD card lifespan**.
* For Raspberry Pi Zero W, **512–1024 MB swap** is typically ideal.
* Use swap mainly to **prevent crashes** during heavy memory operations (like OpenCV image processing).
