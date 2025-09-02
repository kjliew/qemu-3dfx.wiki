# Linux Distros Cheatsheet
## Disclaimer
Tampering with immutable OS root filesystem may carry risks of **"bricking"** a device, such as **Steam Deck(tm)**.
<br><br>IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.<br><br>
May contain _**STRONG**_ language in purveying ideas of thought. _**\*READERS DISCRETION ADVISED\***_
## The Wonderwand 🪄of Linux _"FREE"_ World
In the _"FREE"_ World of Linux distribution, the essence of software distribution was simply _"$ configure && make"_ and the story could have ended there. Everyone should have rejoiced for being _"FREE"_. Unfortunate but TRUE, such simple source-based distribution may be deemed as daunting and gatekeeping into the Wonderful World of FOSS. Hence, Darkness befell for the Red _"Horned"_-Hat in proselytizing RPM packaging, followed by _"Cunning"_-nical Ubuntu/Debian APT packaging and the Arch-_"Angel"_ concise Pacman packaging. In a nutshell, distributing software in such a way agnostic to Linux distros had become challenging. However, commercials loved it, as the _"FREE"_ will of FOSS was bended into Elixir of Wealth.
## QEMU Binary Package for Linux Distros
For honorable _**\*Donors\***_ supporting the Project and **Games Preservation**, QEMU binary package for Linux distros offers support for specific Linux distros native packaging systems for simplicity and consistency. Instructions for installing and uninstalling are provided as followed. Require **`'sudo'` root privilege**.

### Steam Deck(tm) SteamOS / Arch Linux
<img width="345" height="45" alt="image" src="https://github.com/user-attachments/assets/f83af8b6-42f7-4b3f-9ced-d87175ca44c3" />

For **Steam Deck(tm) SteamOS**, **Arch Linux** or any downstream Linux distros based on the **Pacman packaging system**:
1. Verify package signature integrity
```
$ /home/deck/Downloads/qemu-3dfx-10.0.0.g161c165-1-x86_64-arch.run
..package sign verification OK
```
2. (**SteamOS-only**) Sync and fully updated for release branch
```
$ steamos-select-branch rel
$ steamos-update check
$ steamos-update
```
3. (**SteamOS-only**) Enable write-access to SteamOS root filesystem
```
$ sudo steamos-chroot --partset self --allow-self --no-overlay
# steamos-readonly disable
# mount /home
```
4. Install Pacman package in **`'.run'`** wrapper
```
# /home/deck/Downloads/qemu-3dfx-10.0.0.g161c165-1-x86_64-arch.run
```
5. (**SteamOS-only**) Reverse step #3 to Re-enable SteamOS read-only root filesystem
```
# umount /home
# steamos-readonly enable
# exit
```
6. Verify the installed QEMU featuring qemu-3dfx
```
$ qemu-system-i386 --version
```
7. Uninstall Pacman package
<br>Repeat step #2, #3 and #5 replacing #4 in between with:
```
# pacman -Rusc qemu-3dfx
```
Due to the nature of SteamOS immutable OS filesystem, Pacman packages installed into root filesystem are lost upon OTA update. **These instructions need to be repeated to restore QEMU featuring qemu-3dfx <ins>after every OTA update</ins>**.

### Ubuntu / Debian
<img width="321" height="45" alt="image" src="https://github.com/user-attachments/assets/c8f8ea26-662f-4877-bb9e-853e3c202c94" />

For **Ubuntu**, **Debian** or any downstream Linux distros based on the **Debian APT packaging system**:
1. Sync and update apt repo and file database.
```
$ sudo apt update
$ sudo apt dist-upgrade
$ sudo apt install apt-file
$ sudo apt-file update
```
2. Verify package signature integrity
```
$ ./qemu-9.2.0-3dfx-e5562fa-ubn22.04.run
..package sign verification OK
```
3. Install package
```
$ sudo ./qemu-9.2.0-3dfx-e5562fa-ubn22.04.run
```
4. Uninstall package
```
$ sudo ./qemu-9.2.0-3dfx-e5562fa-ubn22.04.run --purge
```
## What About "Linux" Beyond The Norm
Ubuntu, Debian and their respective downstream variants combined make up the largest share of Linux distros for desktop computing use cases. So the numbers speak. Arch Linux has been the preferred Linux distro in showcasing QEMU featuring qemu-3dfx on [YouTube channel](https://www.youtube.com/@qemu-3dfx/videos) while SteamOS is just a derivative of Arch Linux. When honorable _**\*Donors\***_ do step in and request for support of specific Linux distros, such request may be considered. Many who daily drive _Linux Beyond the Norm_ are also techies with advanced knowledge in the Art of Linux, so building qemu-3dfx right from source is just a piece of cake.

As far as **Games Preservation** is concerned, QEMU featuring qemu-3dfx delivers a significant punch in **modern Linux for Retro Gaming** in the foreseeable future. The maturity of Linux KVM is unmatched in any other hypervisors, often making Windows games twice as fast on QEMU virtual machines for max-out visuals/audio quality in re-imagining Good Old Windows Games on modern systems in the **Peace-Of-Mind of VM isolation**. Indeed **A FOOLS' pretense**, as one may have called, for any PC emulation to defy Intel/AMD years of engineering investment in x86 virtualization when it matters. Enough of the **Accuracy \*BS\*** talks in the **\*STUPID\*** and **\*RETARDED\*** PC emulation that would not even embrace modern GPU Acceleration for the **\*USELESS\*** Voodoos emulation _**"all-done-in-software"**_. With every generations of GPU uplift, QEMU featuring qemu-3dfx improves significantly for Windows games, much more than any solutions banking hard on CPU brute-force in emulation for GPU workloads. When such FOOLS rejoiced for an overclocked **Ryzen 9 9950X3D ($599 MSRP 170W TDP)** running Pentium II 450MHz and K6-III 400MHz at 100% speed, the **$399 MSRP 25W TDP Steam Deck(tm)** would have embarrassed the Ryzen 9 9950X3D with QEMU featuring qemu-3dfx while remained portable for **"Play Anywhere, Play Anytime"**. When one did the maths, playing on **Steam Deck(tm)** with QEMU featuring qemu-3dfx may have even paid off the _**\*Donate\***_ for **Games Preservation** over time through one's saving in electricity bills.

What a JOKE to be with modern Linux while being clueless about an awesome Retro Gaming experience made possible through Linux KVM...🤣 Have FUNs🤣..!

> The whole "super accurate LLE", "cycle-accurate" etc. in PCem/86Box for playing Windows games seems to be some fanatic artifacts out of lacking the know-hows to "virtualize" and embrace GPU acceleration. It is stupid and need to die.
>
> I have no idea who came up with the *Accuracy \*BS\** garbage for playing Windows game. It is completely nonsense and nonexistent. Please do NOT introduce that mind-fart into PC emulation for playing Windows games.
## Reference
https://blogs.igalia.com/berto/2022/07/05/running-the-steam-decks-os-in-a-virtual-machine-using-qemu/
