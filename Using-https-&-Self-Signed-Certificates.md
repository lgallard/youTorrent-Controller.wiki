Due to Google is now more strict in the handling of SSL certificates in Android, they forced developers stop using insecure implementations for self-signed certificates. To accomplish this now you must use a BouncyCastle Keystore (BKS) to use self-signed certificates with youTorrent Controller.


You can use this keystore




This document explains how get the self-signed certificate from your uTorrent server, how to create a BKS file with that certificate, and how to use it in youTorrent Controller.

###Getting the self-signed certificate 


1.  Get the your the certificate from your uTorrent server:

   ```
   openssl s_client -showcerts -connect 192.168.1.101:8080 </dev/null > utorrent.crt
   ```
   In this example uTorrent IP address is 192.168.1.101 and is listening on port 8080. 

2. Edit the  utorrent.crt, and leave only the certificate information:

   ```
-----BEGIN CERTIFICATE-----
MIICTjCCAbegAwIBAgIBADANBgkqhkiG9w0BAQUFADBtMQswCQYDVQQGEwJVUzEL
MAkGA1UECAwCQ0ExFjAUBgNVBAcMDVNhbiBGcmFuY2lzY28xEzARBgNVBAoMCkJp
dFRvcnJlbnQxETAPBgNVBAsMCHVUb3JyZW50MREwDwYDVQQDDAh1VG9ycmVudDAe
Fw0xNjA0MDMxOTM5MDBaFw0xNzA0MDgxOTM5MDBaMG0xCzAJBgNVBAYTAlVTMQsw
CQYDVQQIDAJDQTEWMBQGA1UEBwwNU2FuIEZyYW5jaXNjbzETMBEGA1UECgwKQml0
VG9ycmVudDERMA8GA1UECwwIdVRvcnJlbnQxETAPBgNVBAMMCHVUb3JyZW50MIGf
MA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDZCjmFZb/lS/Va4KGXPaaMZvRi5vo5
2z8d0T3V1sm7hr/2eZibWvRoKei2cgV86UYbLm+Wj5MMVaMXBuorRooIcf9HnwqD
lrJwmfZ67KwBodFSZd5fRtAFjHy2HtkhQe3nEDHYLAEiytUY0YEQ+4rG4uYrOOEa
WWqlDmzynlWoVQIDAQABMA0GCSqGSIb3DQEBBQUAA4GBAGmwuL5Toz8k8okM5i6T
wMm/tiuF1d18RaFBX5TpxYFw9IVXnY/OfBdgdMrBjA9+JAQc4RsGyPQk3rIyxIos
pbys7HiLgrq96f8qx2qNggSs9edGcnPOdaCgw//eMxL0LwTeJcutCgcGsqU5uaG8
E4qIfUbXSwWTfuEuCOrveO3p
-----END CERTIFICATE-----

   ```

   ```
   Country Name (2 letter code) [GB]:US
   State or Province Name (full name) [Berkshire]: FL
   Locality Name (eg, city) [Newbury]:Miami
   Organization Name (eg, company) [My Company Ltd]: None Ltd
   Organizational Unit Name (eg, section) []: Information Technology
   Common Name (eg, your name or your server's hostname) []: your.domain.com
   Email Address []: youremail@domain.com
   Please enter the following 'extra' attributes
    to be sent with your certificate request
   A challenge password []:
   An optional company name []:
   ```

3. Remove Passphrase from Key

   ```
   cp qbserver.key qbserver.key.org
   openssl rsa -in qbserver.key.org -out qbserver.key
   ```

4. Generating a Self-Signed Certificate

   ```
   openssl x509 -req -days 730 -in qbserver.csr -signkey qbserver.key -out qbserver.crt
   ```


###Creating the BKS keystore using Portecle

Portecle is a user friendly GUI application for creating, managing and examining keystores and more. This is the easies way. 

You can download Portecle from here, the follow these steps:

![New Keystore](https://c2.staticflickr.com/2/1645/25843963135_3f150e17fa_z.jpg)

<details> 
  <summary> ======= **Click here to see the remaining screenshots** =======</summary>
![BKS](https://c2.staticflickr.com/2/1516/25723034052_528a59cd19_z.jpg)
![Import Trusted Certificate](https://c2.staticflickr.com/2/1505/25543273530_fc3cbde9c7_o.png)
![qbserver.crt](https://c2.staticflickr.com/2/1462/25843963225_7c33e8f961_o.png)
![Could not establish...](https://c2.staticflickr.com/2/1500/25213454164_b030a52456_o.png)
![Certificate deteails](https://c2.staticflickr.com/2/1563/25723034162_47c50083c8_o.png)
![Accept the certificate?](https://c2.staticflickr.com/2/1539/25817919246_2eb475ccbf_o.png)
![Alias](https://c2.staticflickr.com/2/1673/25217386103_675d0ee11b_o.png)
![Import sucessful](https://c2.staticflickr.com/2/1712/25843963385_c8bd635e7f_o.png)
![Imported certificate](https://c2.staticflickr.com/2/1537/25843963425_587aba4cd4_o.png)
![Save Keystore](https://c2.staticflickr.com/2/1669/25817919406_816bbb7ddb_o.png)
![Set Keystore Password](https://c2.staticflickr.com/2/1644/25843963465_560e97e273_o.png)
![Save Keystore As](https://c2.staticflickr.com/2/1691/25843963515_aeb861428e_o.png)
</details>

###Creating the BKS keystore using keytool

Download the latest Bouncy Castle Provider from <a href="https://www.bouncycastle.org/latest_releases.html" target="_blank">here</a>. This examples uses version jdk15on-154

```
wget https://www.bouncycastle.org/download/bcprov-jdk15on-154.jar
```

```
keytool -provider org.bouncycastle.jce.provider.BouncyCastleProvider -providerpath ./bcprov-jdk15on-154.jar -importcert -v -trustcacerts -file qbserver.crt -alias your.domain.com -keystore qbc.bks -storetype BKS -storepass 'testtest'
```

###Using the BKS keystore in qBittorrent Controller

1. In Settings configure your hostname
2. And then go to Advanced settings
3. In Advanced,  enable the https
4. Then touch on Self-signed certificate keystore
<BR/>
<BR/>
   ![Settings](https://c2.staticflickr.com/2/1506/25823724346_bd6c429cd3.jpg)
   ![Enable https](https://c2.staticflickr.com/2/1570/25728830852_250595e173.jpg)
<BR/>
<BR/>
5. Browse to the directory paths where the keystore was saved
6. Choose the keystore file
<BR/>
<BR/>
   ![Download directory](https://c2.staticflickr.com/2/1598/25549072170_46196d9ec0.jpg)
   ![Keystore](https://c2.staticflickr.com/2/1539/25728832172_6c0b2f8649.jpg)
<BR/>
<BR/>
7. Check you chose the correct keystore file
8. Set your keystore password (or leave it b kank if apply)
<BR/>
<BR/>
   ![Checking](https://c2.staticflickr.com/2/1592/25823727286_51a2243781.jpg)
   ![Keystore password](https://c2.staticflickr.com/2/1661/25850123935_8dc04f186d.jpg)
<BR/>

### References ###
	
* <a href="http://www.akadia.com/services/ssh_test_certificate.html" target="_blank">How to create a self-signed SSL Certificate</a>
* <a href="http://stackoverflow.com/questions/4065379/how-to-create-a-bks-bouncycastle-format-java-keystore-that-contains-a-client-c" target="_blank">How to create a BKS (BouncyCastle) format Java Keystore that contains a client certificate chain</a>