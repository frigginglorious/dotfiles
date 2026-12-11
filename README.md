# dotfiles

On my Framework 16 laptop on Fedora 43, these are my configuration files for Sway tiling window manager (with Waybar), Alacritty for terminal, with zsh and oh-my-zsh for config settings.


Config for sway goes in ~/.config/sway/config

includes swapping ctrl / alt keys for mac-friendly, and waybar

```
sudo dnf install @sway-desktop-environment
sudo dnf install waybar
sudo dnf install alacritty
# OR
dnf copr enable scottames/ghostty && dnf install ghostty 
sudo dnf install fuzzel
sudo dnf install fastfetch
sudo dnf install brightnessctl

sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```




![Screenshot of a web browser, IDE, file manager, and terminal emulator tiled on screen, with an app launcher in the middle](screenshot.jpg)



Monitor configs:
```
swaymsg -t get_outputs
```
output "Dell Inc. DELL P2419HC H6CJJQ2" pos 0 0 scale 0.75

output "BOE 0x0BC9 Unknown" pos 1920 0 res 1920x1200



nano /sys/power/mem_sleep
```
[deep]
```