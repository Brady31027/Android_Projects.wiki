* Connect to Ethernet
  * Notice to connect host and device under the same domain
<pre>
  adb connect 192.168.2.132
  adb devices
  // result should look like: 
  // 192.168.2.132:5555	device
</pre>

* Connect to Wifi
<pre>
$ adb shell am startservice \
    -n com.google.wifisetup/.WifiSetupService \
    -a WifiSetupService.Connect \
    -e ssid { Network_SSID } \
    -e passphrase { Network_Passcode }
</pre>

* Verify WiFi connection status
<pre>
$ adb logcat -d | grep Wifi
...
V WifiWatcher: Network state changed to CONNECTED
V WifiWatcher: SSID changed: ...
I WifiConfigurator: Successfully connected to ...
</pre>

* Verify WiFi transaction
<pre>
$ adb shell ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=57 time=6.67 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=57 time=55.5 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=57 time=23.0 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=57 time=245 ms
</pre>

* Clear WiFi settings
<pre>
$ adb shell am startservice \
    -n com.google.wifisetup/.WifiSetupService \
    -a WifiSetupService.Reset
</pre>

* Reference
  * https://android.jlelse.eu/getting-started-with-android-things-b73be3295b42 