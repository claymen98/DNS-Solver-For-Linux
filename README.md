# DNS-Solver-For-Linux
Ini adalah hanya untuk linux(Ubuntu), jika berlaku masalah seperti internet ada, boleh buka sesetengah laman sesawang, tetapi ada yang tidak boleh buka. Saya dapat penyelesaian di mana terdapat masalah pada DNS_PROBE_FINISHED_NXDOMAIN.

Kita debug step yang betul sekarang.

STATUS ANDA SEKARANG

DNS sudah betul:
* 1.1.1.1
* 8.8.8.8

Tapi masih error -> bermaksud:
* DNS query tidak sampai dengan betul atau
* systemd-resolved/stub 127.0.0.53 bermasalah atau
* router masih inject DNS lama/intercept.

FIX TAHAP DALAM (WAJIB BUAT INI)
1. BYPASS systemd stub (paling penting)
Sekarang /etc/resolv.conf anda guna:

 127.0.0.53 (stub resolver).

Tukar ke mode DIRECT.

Tukar resolv.conf jadi static

Bash Terminal
> sudo rm /etc/resolv.conf

Kemudian:

Bash Terminal
> echo -e "nameserver 1.1.1.1\nnameserver 8.8.8.8" | sudo tee /etc/resolve.conf

2. Lock supaya system tidak overwrite lagi.

Bash Terminal
> sudo chattr +i /etc/resolve.conf

Ini penting (kalau tidak, system akan revert balik ke 127.0.0.53)

3. Restart network total

Bash Terminal
> sudo systemctl restart NetworkManager

4. TEST DNS DIRECT

Bash Terminal
> nslookup google.com

dan

Bash Terminal
> dig google.com

