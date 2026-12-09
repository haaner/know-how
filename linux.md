# APC

### Status der USV abfragen

    apcaccess

### Batterie der USV kalibrieren und Datum ändern

    systemctl stop apcupsd
    apctest

10 bzw. 4 auswählen

# apt / dpkg 

#### Installierte Pakete der Größe nach sortieren auflisten
		
	dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -n
		
#### Installierte (Alt-)Kernel auflisten
	 
	dpkg --list | grep -i -E --color 'linux-image|linux-kernel' | grep '^ii'

#### Alt-Kernel entfernen

	apt purge linux-image-$i-generic linux-headers-$i-generic linux-modules-$i-generic
		
#### Kernel reinstallieren
	 
	apt-get install --reinstall linux-image-generic linux-image-5.15.0-88-generic
		
#### Separates Repository hinzufügen
	
	add-apt-repository ppa:rdiff-backup/rdiff-backup-backports
	add-apt-repository ppa:ondrej/php	
	
#### Repository-Key hinzufügen
	
	apt-key adv --keyserver keyserver.ubuntu.com --recv 3B4FE6ACC0B21F32
	apt-key export 3B4FE6ACC0B21F32 | gpg --dearmour -o key.gpg
	apt-key del 3B4FE6ACC0B21F32
	mv key.gpg /etc/apt/trusted.gpg.d
				
#### Security-Updates anzeigen

	apt list --upgradable | grep security

#### Nur Security-Updates einspielen
	
	apt-get -s dist-upgrade | grep "^Inst" | grep -i securi | awk -F " " {'print $2'} | xargs apt-get install

#### Zurückgehaltene Pakete einspielen

	apt dist-upgrade # falls dies nicht hilft:
	apt install --only-upgrade failing-package # falls dies nicht hilft:
	apt --with-new-pkgs upgrade failing-package

#### Dritt-Repository in Unattended Upgrades einbeziehen

Nach Ausführung von `apt policy`:

	...
 	500 https://ppa.launchpadcontent.net/ondrej/php/ubuntu jammy/main i386 Packages
     release v=22.04,o=LP-PPA-ondrej-php,a=jammy,n=jammy,l=PPA for PHP,c=main,b=i386
     origin ppa.launchpadcontent.net
	...

die Werte von o= und a= in der Datei /etc/apt/apt.conf.d/50unattended-upgrades innerhalb von Unattended-Upgrade::Allowed-Origins folgendermaßen hinzufügen:

   	"LP-PPA-ondrej-php:${distro_codename}";

Innerhalb des Unattended-Upgrade::Origins-Pattern kann man auch mit erweiterten Syntaxen der folgenden Form arbeiten:

	Unattended-Upgrade::Origins-Pattern {
			"origin=https://packager.io/gh/zammad/zammad,component=main";
			"o=elastic,a=stable";
			"site=download.onlyoffice.com";
	};

Die Keywords der Release-Patterns lauten:

    a, archive, or suite
    c or component
    l or label
    o or origin
    n or codename
    oder einen Hostnamen vermittels *site*

Um obige Parameter zu ermitteln sind die Dateien unterhalb von /var/lib/apt/lists/HOSTNAME_*_InRelease relevant. 

#### Unattended Upgrades mehrfach täglich ausführen

    systemctl list-timers 'apt-daily*' --all
    
    systemctl edit apt-daily.timer
    
        [Timer]
        OnCalendar=
        OnCalendar=*-*-* 00,06,12,18:00
        RandomizedDelaySec=30m

    systemctl edit apt-daily-upgrade.timer

        [Timer]
        OnCalendar=
        OnCalendar=*-*-* 00,06,12,18:00
        RandomizedDelaySec=1h
    
    systemctl daemon-reload
    systemctl restart apt-daily.timer
    systemctl restart apt-daily-upgrade.timer

In /etc/apt/apt.conf.d/20auto-upgrades die Zeilen anpassen zu:
        
        APT::Periodic::Update-Package-Lists "always";
        APT::Periodic::Unattended-Upgrade "always";
    
#### Manuell installierte Pakete anzeigen

	apt-mark showmanual		

#### Paket-Selektion erstellen

	dpkg --get-selections > packages.lst
	
#### Paket-Selektion einspielen

	apt-cache dumpavail | dpkg --merge-avail
	dpkg --set-selections < packages.lst
	apt install dselect ; apt dselect-upgrade

#### Konfigurationen cleanen:
	
	find /etc \( -iname '*-' -o -iname '*~' -o -iname '*.bak' -o -iname '*.old' -o -iname '*.ucf-*' -o -iname '*.dpkg-*' -o -iname '*.distUpgrade' \) -exec rm '{}' +


# Bash

#### History während laufender Session deaktivieren

    set +o history

Ein nachgeschaltetes "history -c" ist leider nicht immer wirkungsvoll!


# Disk 

#### Block-Devices inklusive Größen und RAID-Gruppierung auflisten
		
	lsblk
		
#### UUIDs auflisten
	
	lsblk -lf
		

# Getty

## Auto-Login aktivieren

	systemctl edit getty@tty2 

Im Editorfenster die folgenden Zeilen ergänzen:

	[Service]
	ExecStart=
	ExecStart=-/sbin/agetty --noclear -a <username> %I $TERM

Nach dem Abspeichern die systemd-Konfiguration neuladen und den TTY-Getty neustarten:

	systemctl daemon-reload 
	systemctl restart getty@tty2


# LightDM

## Auto-Login aktivieren

/etc/lightdm/lightdm.conf bearbeiten und folgende Zeilen im Abschnitt [Seat:*] ergänzen bzw. den Abschnitt komplett hinzufügen:

	[Seat:*]
	autologin-user=DEIN_BENUTZERNAME
	autologin-user-timeout=0

# MD

#### RAID1 anlegen
	
	mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sda3 /dev/sdc3
		
#### Platte aus RAID-Verbund entfernen
	
	mdadm --manage /dev/md0 --fail /dev/sda1
	mdadm --manage /dev/md0 --remove /dev/sda1
		
#### Platte in RAID-Verbund aufnehmen
	
	mdadm --manage /dev/md0 --add /dev/sda1

#### RAID löschen
	
	mdadm --stop /dev/md1 
	mdadm --remove /dev/md1
	mdadm --zero-superblock /dev/sdb1 /dev/sdd1 # wichtig sonst gibts evtl. Probleme beim Booting (mit grub)
		
#### RAID wieder starten (um zuvor gestoppte Verbünde wieder zu starten)
	
	mdadm --assemble --scan	
		
#### Platte aus Verbund nehmen und durch neue Platte ersetzen
		
	mdadm --manage /dev/md0 --fail /dev/sda1
	mdadm --manage /dev/md1 --fail /dev/sda2
	mdadm /dev/md0 -r /dev/sda1
	mdadm /dev/md1 -r /dev/sda2
	grub-install /dev/sdb
	
	halt
		
	sfdisk -d /dev/sdb | sfdisk /dev/sda
	mdadm /dev/md0 -a /dev/sda1
	mdadm /dev/md1 -a /dev/sda2
	grub-mkdevicemap -n
	grub-install /dev/sda

#### Re-Sync stoppen

    echo frozen > /sys/block/md0/md/sync_action
    echo none > /sys/block/md0/md/resync_start
    echo idle > /sys/block/md0/md/sync_action

#### Check bzw. Repair starten

    echo check > /sys/block/md0/md/sync_action
    echo repair > /sys/block/md0/md/sync_action

#### Status anzeigen

    cat /proc/mdstat

### RAID-Verbund gewaltsam nur mit einer Platte starten

Damit kann ein Array mit einer Platte gestartet werden, die evtl. sogar als FAILED markiert und entfernt wurde - die bisherigen Platten des Arrays werden beim Assemblieren nicht berücksichtigt - allerdings gibt es kein Zurück mehr, sobald der Superblock, der eigentlichen ursprünglich aktiven Array sdb2 genullt wurde - das Zeroing ist aber notwendig sonst wird beim nächsten regulären Array-Start sdb2 wieder als führend angesehen.

Alles in allem - vorher ein Backup machen, wenn man folgendes zum ersten Mal probiert!

    mdadm --assemble --readonly --force /dev/md1 /dev/sda2
	mdadm --zero-superblock /dev/sdb2
    mdadm --stop /dev/md1
    mdadm --assemble --force /dev/md1 /dev/sda2
    mdadm --stop /dev/md1
    mdadm --start /dev/md1 # Nun sollte der Array nur noch aus sda2 bestehen


# LVM

#### Snapshot erstellen, wiederherstellen bzw. löschen:
	
	lvcreate  -L360G -s -n 150-disk-snap /dev/ubuntu-vg/server150-disk
	lvconvert --merge /dev/ubuntu-vg/150-disk-snap
	lvs -a # zeigt an wie lange die endgültige Wiederherstellung noch dauert
	lvremove /dev/ubuntu-vg/150-disk-snap

#### Falls eine Snapshot-Wiederherstellung fehlschlägt:
     
Den Server bzw. Prozess herunterfahren, der die ursprüngliche LV blockiert
     
	lvchange --refresh ubuntu-vg
	lvs

Sobald der Data%-Wert auf 0 heruntergezählt hat, ist der Snapshot gemerged.

#### LV klonen
	
	lvconvert --type mirror --alloc anywhere -m1 /dev/rootvg/test
	lvs -a -o +devices | egrep "LV|test"

> LV              VG     Attr       LSize .. ove Log       Cpy%Sync Convert Devices                          
> test            rootvg mwi-aom--- 1.00g      [test_mlog] 100.00           test_mimage_0(0),test_mimage_1(0)
> [test_mimage_0] rootvg iwi-aom--- 1.00g                                   /dev/sda5(87200)                 
> [test_mimage_1] rootvg iwi-aom--- 1.00g                                   /dev/sda5(36009)                 
> [test_mlog]     rootvg lwa-aom--- 4.00m                                   /dev/sda5(66575)                 

Check that Cpy%Sync is 100% finished; both copies are in sync then. Now let's break the mirror !

	lvconvert --splitmirrors 1 --name testCopy /dev/rootvg/test
	mount /dev/rootvg/testCopy /mnt/test_copy
	
#### LV Binärkopie erstellen
		
	lvcreate --snapshot --name <the-name-of-the-snapshot> --size <size> /dev/volume-group/logical-volume
	lvcreate --name <logical-volume-name> --size <size> the-new-volume-group-name
	dd if=/dev/volume-group/snapshot-name of=/dev/new-volume-group/new-logical-volume


# LUKS

#### Verschlüsselte Partition anlegen und beim Login mounten
	
	lvcreate -L +512M kali-vg -n safe
	cryptsetup luksFormat /dev/kali-vg/safe
	cryptsetup luksOpen /dev/kali-vg/safe safe
	mkfs.ext4 /dev/mapper/safe
	mkdir Safe
	mount /dev/mapper/safe Safe
	touch Safe/test
	umount Safe
	cryptsetup luksClose safe

In /etc/security/pam_mount.conf.xml folgende Zeile einfügen:

	<volume user="heiko" fstype="crypt" path="/dev/kali-vg/safe" mountpoint="~/Safe" options="noatime,noexec,nodev,nosuid" />


# Netzwerk

## Iptables

### Standard-Regeln für V4 und V6

```iptables
*filter
:INPUT ACCEPT [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -p icmp -j ACCEPT
-A INPUT -m conntrack --ctstate INVALID -j DROP
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -p tcp -m multiport --dports 9000,9003 -j ACCEPT
-A INPUT -i eth+ -j REJECT --reject-with icmp-port-unreachable
COMMIT

*filter
:INPUT ACCEPT [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -p ipv6-icmp -j ACCEPT
-A INPUT -m conntrack --ctstate INVALID -j DROP
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -i eth+ -j REJECT --reject-with icmp6-port-unreachable
COMMIT
```

### Masquerading

modprobe ipt_MASQUERADE
iptables -F; iptables -t nat -F; iptables -t mangle -F
iptables -t nat -A POSTROUTING -o wlan0 -j SNAT --to 192.168.0.7
echo 1 > /proc/sys/net/ipv4/ip_forward


# systemctl

#### Aktivierte Services auflisten

	systemctl list-unit-files | grep enabled | sort

#### Service aktivieren

	systemctl enable php7.4-fpm-eibe

#### Service restarten

	systemctl restart apache2 

#### Service erzeugen

	systemctl edit --full --force mein-dienst.service


# systemd-run

#### Einen Prozess starten der maximal 66% CPU nutzt

    systemd-run --user --scope --unit=UNIT1 -p CPUQuota=66% ./process
 
#### Mehrere Prozesse starten, die sich die zugewiese CPU-Last gleichmässig aufteilen

    systemd-run --user --scope --slice=SLICE--unit=UNIT1 ./process1
    systemd-run --user --scope --slice=SLICE--unit=UNIT2 ./process2

    systemctl --user set-property SLICE.slice CPUQuota=100%

#### Slice-Property unsetten

    systemctl --user set-property SLICE.slice CPUQuota=

#### Slice-Properties anzeigen

    systemctl --user show SLICE.slice


# Conntrack

#### Alle Netzwerkverbindungen entfernen, die halboffen sind

	conntrack -D -p tcp --state SYN_RECV


# NFTables

#### Regeln auflisten

	nft list ruleset

#### Sepzielle Tabelle des Regelwerks anzeigen

	nft list table inet f2b-table


# Ubuntu

#### ESM / Pro Generve abstellen

    apt install update-notifier-common
    mv /usr/lib/update-notifier /root/
    apt purge update-notifier-common
    apt purge ubuntu-pro-client
    apt autoremove --purge
    mv /root/update-notifier /usr/lib/

# (Pseudo-)Terminal

### Anzahl der maximal anzeigbaren Spalten anpassen
		
	stty -a | grep columns
	stty columns 120


# UFW

#### Regeln auflisten

	ufw status numbered
		
#### Ports freigeben
		
	ufw allow proto tcp from 88.99.12.250 to any port 22,5666 comment "Hetzner Nagios(neu)"

	
# VIM

### Beim Pasting keine Text-Formatierung durchführen

	:set paste


# VIMdiff

	vimdiff /etc/orig /etc/new
	
	]c :	next difference
	[c :	previous difference
	do 		Gg.überliegende Seite übernehmen (obtain)
	dp 		Momentane Seite behalten (put)
	zo 		open folded text
	zc 		close folded text
    :wincmd w Wechsle zum nächsten Fenster
    :wincmd W Wechsle zum vorherigen Fenster
    [ Ctrl-W W toggle between diff columns -- besser nicht verwenden, weil Window-Manager dann evtl. das Fenster schließen!!! ] 

	
# VirtualBox

### HardDrive <-> VDI klonen

	VBoxManage convertfromraw /dev/sda MyImage.vdi --format VDI
	VBoxManage clonehd --format RAW file.vdi | dd of=/dev/sda


# Xen

### Hosts listen, runterfahren, killen, starten
    
    xl list 
    xl destroy win2008r2
    xl shutdown win2008r2
    xl create /etc/xen/win2008r2

### Gesamten verfügbaren Speicher der phys. Maschine anzeigen

    xl info | grep memory	
