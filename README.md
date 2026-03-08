# WPA2 Handshake Capture & Password Cracking Lab

## Overview

This is a hands-on wireless security lab where I set up an isolated test network, captured a WPA2 handshake using the Aircrack-ng suite, and cracked the pre-shared key using a custom wordlist generated with John the Ripper. Everything was done in a controlled lab environment on hardware I own. No external networks were targeted.

The goal was to understand the full attack chain behind WPA2 key cracking, from putting a wireless adapter into monitor mode all the way through to recovering the plaintext password.

## Lab Environment

**Attack Machine:**
- OS: Kali Linux (bare metal)
- CPU: Intel i7-9700K
- Wireless Adapter: Alfa AWUS036ACHM (USB, monitor mode & injection capable)

**Target Access Point:**
- Router: TP-Link Archer 8
- SSID: `TargetAP_Lab_5`
- Frequency: 5 GHz (Channel 36)
- Security: WPA2-PSK (CCMP)
- Subnet: 192.168.0.1/24

**Client Device:**
- A secondary device connected to the target AP to generate traffic for handshake capture

**Network Isolation:**
- The target AP operates on a separate subnet from the production network
- The AP functions as its own router with a dedicated DHCP scope, providing natural network segmentation through double NAT
- All testing was performed against my own equipment in my own home

## Tools Used

- `airmon-ng` - Manage wireless interface monitor mode
- `airodump-ng` - Capture wireless traffic and handshakes
- `aireplay-ng` - Inject deauthentication frames
- `aircrack-ng` - Crack WPA2 keys using wordlists
- `john` (John the Ripper) - Generate password mutation wordlists

## Step-by-Step Walkthrough

### Step 1: Verify the Wireless Interface

Before doing anything, I ran `iwconfig` to confirm the Alfa adapter was recognized and in managed mode.

```bash
iwconfig
```

The adapter shows up as `wlan0` in `Mode:Managed`, which means it's functioning normally and ready to be switched into monitor mode.

![iwconfig managed mode](screenshots/iwconfig_managed.png)

### Step 2: Kill Interfering Processes

Certain background services like `NetworkManager` and `wpa_supplicant` can interfere with monitor mode by changing channels or trying to reconnect to networks. It's best practice to kill these before starting.

```bash
sudo airmon-ng check kill
```

This killed `wpa_supplicant` which would have caused issues during the capture.

![airmon check kill](screenshots/airmon_kill.png)

### Step 3: Enable Monitor Mode

Next, I switched the adapter from managed mode into monitor mode using `airmon-ng`.

```bash
sudo airmon-ng start wlan0
```

The output confirms that monitor mode was enabled on the interface. The adapter is now `wlan0mon` and the station mode (managed) interface was disabled.

![airmon start](screenshots/airmon_start.png)

### Step 4: Confirm Monitor Mode

I ran `iwconfig` again to verify the adapter was in monitor mode and operating on the correct frequency.

```bash
iwconfig
```

The adapter now shows as `wlan0mon` in `Mode:Monitor`. Ready to capture.

![iwconfig monitor mode](screenshots/iwconfig_monitor.png)

### Step 5: Lock On to the Target AP

Since I already knew the target AP's BSSID and channel from previous reconnaissance, I went straight to a targeted capture. I used `airodump-ng` locked on channel 36 (5 GHz) with the specific BSSID, and set it to write capture files to my handshakes directory.

```bash
sudo airodump-ng -c 36 --band a --bssid F0:A7:31:08:57:24 -w /home/eric/handshakes/TargetAP_Lab wlan0mon
```

A few things to note here:
- The `--band a` flag is important. By default, airodump-ng only scans 2.4 GHz channels. If your target AP is on 5 GHz, you need this flag or you won't see it.
- The `-w` flag specifies a file path and prefix for the capture output files (`.cap`, `.csv`, `.kismet.csv`, etc.)
- Not all wireless adapters support 5 GHz monitor mode and injection. Make sure your hardware is capable before attempting this on the 5 GHz band.

![airodump command](screenshots/airodump_command.png)

### Step 6: Send Deauthentication Frames

In a second terminal, I sent a continuous directed deauthentication attack against the client device connected to the target AP. This forces the client to disconnect and reconnect, which generates the WPA2 4-way handshake that airodump-ng can capture.

```bash
sudo aireplay-ng --deauth 0 -a F0:A7:31:08:57:24 -c C8:6E:08:C8:BA:0E wlan0mon
```

Breaking this down:
- `--deauth 0` sends a continuous flood of deauth frames (use `Ctrl+C` to stop)
- `-a` is the target AP's BSSID
- `-c` is the specific client's MAC address

I used a directed deauth (`-c` flag) rather than a broadcast deauth because in my testing, the broadcast method was not effective against the client device. Targeting the specific client MAC resolved this. This is something to keep in mind: not all devices respond to broadcast deauthentication frames the same way.

![aireplay deauth](screenshots/aireplay_deauth.png)

### Step 7: Capture the WPA2 Handshake

Back in the airodump-ng terminal, after the deauth forced the client to reconnect, the WPA handshake appeared in the top-right of the capture window.

The key indicator is the text: `WPA handshake: F0:A7:31:08:57:24`

Once this appears, you can stop both airodump-ng and aireplay-ng with `Ctrl+C`. The handshake is saved in the `.cap` file.

You can also confirm the handshake was captured by looking at the `EAPOL` label in the station's Notes column. EAPOL (Extensible Authentication Protocol over LAN) frames are the authentication frames that make up the 4-way handshake.

![airodump handshake captured](screenshots/airodump_handshake.png)

### Step 8: Create a Base Password File

For the cracking phase, I built a custom targeted wordlist rather than using a generic one like `rockyou.txt`. The idea is to start with a base password and generate mutations from it.

First, I created a simple text file with the base password:

```bash
echo 'SecurePass_2026!' > /home/eric/custom_wordlists/base.txt
cat /home/eric/custom_wordlists/base.txt
```

**Note:** Use single quotes around the password if it contains special characters like `!`. In Bash, double quotes will interpret `!` as a history expansion character and break the command.

![base list creation](screenshots/base_list_creation.png)

### Step 9: Generate a Mutation Wordlist with John the Ripper

Using John the Ripper's rule engine, I generated a large wordlist of password mutations from the base password. John applies transformations like case toggling, character substitution, number appending/prepending, reversal, and many other patterns that reflect how real people tend to create passwords.

```bash
john --wordlist=/home/eric/custom_wordlists/base.txt --rules=All --stdout > /home/eric/custom_wordlists/wordlist.txt
```

This generated over 7.3 million mutations from a single base password. In a real-world scenario, you might use multiple base words combined with targeted rules based on OSINT gathered about the target.

The `--rules=All` flag applies every mutation ruleset John has available. For a more focused approach, you could use specific rulesets like `--rules=Jumbo` or `--rules=Best64`.

![john mutations](screenshots/john_mutations_gen.png)

### Step 10: Crack the WPA2 Key

Finally, I used `aircrack-ng` to run the wordlist against the captured handshake.

```bash
sudo aircrack-ng -a2 -b F0:A7:31:08:57:24 -w /home/eric/custom_wordlists/wordlist.txt /home/eric/handshakes/TargetAP_Lab-01.cap
```

Breaking this down:
- `-a2` specifies WPA2 mode
- `-b` is the target AP's BSSID
- `-w` points to the wordlist
- The last argument is the capture file containing the handshake

The key was found successfully: `SecurePass_2026!`

Aircrack-ng processed 788.26 keys per second and found the match in the first batch of the 4.6 million+ key wordlist.

![aircrack command](screenshots/aircrack_cmd.png)
![key found](screenshots/key_found.png)

## Key Takeaways

**5 GHz requires explicit configuration.** Most default aircrack-ng tools only scan 2.4 GHz. Use `--band a` for 5 GHz. Also make sure your adapter hardware actually supports 5 GHz monitor mode and injection.

**Broadcast deauth doesn't always work.** Some client devices ignore broadcast deauthentication frames. Using directed deauth with the `-c` flag to target a specific client MAC is more reliable.

**Custom wordlists beat brute force.** A targeted wordlist built from intelligent mutations is far more effective than raw brute force. Tools like John the Ripper can generate millions of realistic password variations from a single base word.

**Kill interfering processes first.** Services like `NetworkManager` and `wpa_supplicant` will interfere with monitor mode and can cause failed captures. Always run `airmon-ng check kill` before starting.

**Always use single quotes for special characters in Bash.** Double quotes interpret characters like `!` as special operators. Single quotes treat everything literally.

## Defensive Considerations

From a blue team perspective, there are several ways to defend against this type of attack:

- **Use strong, random passwords.** The password in this lab was crackable because it followed a predictable human pattern. A truly random 20+ character passphrase would not be feasibly cracked with a wordlist.
- **Enable 802.11w (Management Frame Protection).** This protects against deauthentication attacks by cryptographically signing management frames. Clients and APs that support MFP will reject forged deauth frames.
- **Use WPA3 where possible.** WPA3-SAE replaces the PSK handshake mechanism entirely and is resistant to offline dictionary attacks.
- **Monitor for deauth floods.** A WIDS (Wireless Intrusion Detection System) can detect large volumes of deauthentication frames, which is a strong indicator of an active attack.

## Disclaimer

This lab was performed entirely on equipment I own, on an isolated network, in my own home. No external or third-party networks were accessed or tested. This project is for educational purposes to understand wireless security concepts and attack/defense methodologies.

## Author

**Eric Krzeczowski**
- GitHub: [ekrzeczowski](https://github.com/ekrzeczowski)
- Certifications: CompTIA A+, Network+, Security+ | CIOS | CSIS
