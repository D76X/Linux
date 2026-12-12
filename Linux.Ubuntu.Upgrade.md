# Ubuntu Upgrade

# Q01

I have the following situation: what should I do?
THE SITUATION IS THE FOLLOWING:

---

Ubuntu 26.04 LTS is now available, you have 24.04

```
Foreign Packages Installed

The following unofficial packages are currently installed:

kicad......Installed from: LP-PPA-kicad-kicad-10.0-releases
kicad-demos.....Installed from: LP-PPA-kicad-kicad-10.0-releases
kicad-doc-en..Installed from: LP-PPA-kicad-kicad-10.0-releases
kicad-footprints.........Installed from: LP-PPA-kicad-kicad-10.0-releases
kicad-libraries..... Installed from: LP-PPA-kicad-kicad-10.0-releases
kicad-packages3d....Installed from: LP-PPA-kicad-kicad-10.0-releases
kicad-symbols.......Installed from: LP-PPA-kicad-kicad-10.0-releases
kicad-templates..........Installed from: LP-PPA-kicad-kicad-10.0-releases
nvidia-driver-550........Installed from: unknown origin

It is recommended to install supported versions from the Ubuntu archive, 
and try the upgrade again.

Do you want to continue the upgrade anyways?
No
Yes

```

---

# Q01-ANSWER-01: Gemini Flash

Choose **No** right now. The installer is warning about third-party PPA packages (`kicad*` from the KiCad 10 PPA) 
and an `nvidia-driver-550` package with an unknown origin. Upgrading directly with third-party graphics drivers 
and external PPAs often causes dependency conflicts, held-back packages, or a black screen/broken display after reboot.

Clean up or switch those foreign packages to standard Ubuntu archive versions first, 
then restart the upgrade to Ubuntu 26.04 LTS.

### Recommended Action Plan

1. **Select `No` in the upgrade prompt** so the release upgrader exits cleanly without making partial changes.
*Verification:* The upgrader closes and returns you to a normal desktop or terminal prompt.

2. **List your installed PPA and NVIDIA packages** so you know exactly what is being removed or switched.
```bash
apt list --installed | grep -E "kicad|nvidia"

```


*Verification:* The command outputs your installed `kicad*` and `nvidia*` package names.
3. **Handle the KiCad 10 PPA packages** by removing the PPA cleanly or switching to Ubuntu's official repository version.
* **Option A (Safest for upgrading):** Remove the KiCad PPA and its PPA packages before upgrading, then reinstall KiCad from Ubuntu 26.04 afterward if needed:

```bash
sudo apt install ppa-purge
sudo ppa-purge ppa:kicad/kicad-10.0-releases

```


*(If `ppa-purge` is not available or fails on a repository URL, remove the PPA file in `/etc/apt/sources.list.d/` and remove the `kicad*` packages with `sudo apt remove --autoremove "kicad*"`.)*
*Verification:* Running `apt policy kicad` no longer shows `LP-PPA-kicad-kicad-10.0-releases` as an active source.


4. **Handle `nvidia-driver-550` ("unknown origin")** so graphics drivers do not block or break the release upgrade.
* Check what is currently installed and available:
```bash
ubuntu-drivers devices

```


* Remove the unknown-origin driver packages cleanly before upgrading, or switch to standard Ubuntu drivers via `ubuntu-drivers`:
```bash
sudo apt remove --autoremove "nvidia-driver-550*" "libnvidia-*" "nvidia-dkms-550*"

```


*(After upgrading to 26.04 LTS, install a supported driver with `sudo ubuntu-drivers install` or via **Additional Drivers**.)*
*Verification:* `nvidia-smi` reports no loaded driver or `command not found`, and `apt list --installed | grep nvidia` shows no leftover `nvidia-driver-550` packages.


5. **Refresh package metadata and make sure 24.04 is fully up to date** before retrying the upgrade.
```bash
sudo apt update && sudo apt full-upgrade -y

```


*Verification:* `apt update` completes with zero errors or missing repository warnings, and `full-upgrade` finishes cleanly.
6. **Run the Ubuntu 26.04 LTS upgrade again** once the foreign packages are resolved.
```bash
sudo do-release-upgrade

```


*Verification:* The upgrader proceeds past the foreign-packages check without `nvidia-driver-550` or the KiCad 10 PPA listed as blockers.

---

### Why `Yes` Is Risky Here

* **`nvidia-driver-550` (unknown origin):** Proprietary NVIDIA kernel modules (`DKMS`) frequently fail to build against a newer kernel during a major LTS jump, leaving you without hardware acceleration or booting to a text console.
* **KiCad 10 PPA packages:** External PPAs built for 24.04 (`noble`) can conflict with library versions in 26.04 (`resolute`) or stay pinned to outdated builds.