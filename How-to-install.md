# Installation of sb_bt

I assume you have a small Linux machine with a working BlueTooth adapter.

If you have an x86 Linux machine, you might want to download the sb_bt binary executable.  
Otherwise you can compile the code yourself as follows:
  - Download the source (sb_bt.c) and compile it using:
  - `#  gcc -lm -lbluetooth -g -o sb_bt sb_bt.c`

You might need to install some libraries like bluez-libs and bluez-libs-devel.

Now you have an executable sb_bt. Next step is to find the BlueTooth address of the SunnyBoy:  
`# hcitool scan`

This should give back something like:  
<pre><code>Scanning ...  
    00:80:25:A4:B6:C2    SMA001d Creagraphy SMA SN2002170091
</code></pre>

In this example, 00:80:25:A4:B6:C2 is the Bluetooth address of the inverter.  
You also need the user-password of your inverter, if you didn't change it, it will be 0000 (it is advised to change it though).

You can test the sb_bt tool by using the following command line  
`# ./sb_bt -a 00:80:25:A4:B6:C2 -p 0000 -f test -v`

This will give output like:
<pre><code>Connected to SunnyBeam with name: SMA001d Creagraphy SMA SN2002170091 (Serial: 2002170091)  
Bluetooth signal strength: 76 %  
Logon succeeded  
Total kWh: 653.809  
Current kW: 1.299  
Current Net Volt: 238.80  
Net Ampere: 5.439  
Net Freq: 49.99  
PV Volt: 262.00  
PV Ampere: 53.20  
</code></pre>

This also creates a file like "test2012-09-05.csv" in the current directory.

If this all works, it is advised to create a cron job, to call the sb_bt command every 5 minutes.  
Edit /etc/crontab, and add the following lines (check the directory paths etc.)
<pre><code>\# Read the SunnyBoy every 5 minutes
\*/5 * * * * root  /home/sb_bt/sb_bt -t -a 00:80:25:A4:B6:C2 -p 0000 -f /tmp/pv- ; /home/sb_bt/upload
</code></pre>The upload script is optional, you should create that yourself.
I created one to upload the csv file to my server with scp, and then call a webpage (with curl) that processes the values.

See http://www.web-op-maat.nl/grafieken for the results.
