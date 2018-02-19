**`netsh interface ip set address name = `**`"Połączenie lokalne" `**`source`**`= static 192.168.1.10 255.255.255.0 192.168.1.1 1`
<br/><br/>
**`netsh interface ip set dns`**` "Połączenie lokalne" `**`static`**`194.204.159.1`**` primary`**
<br/><br/>
**`netsh interface ip add dns`**` "Połączenie lokalne" 194.204.159.16`**` primary`**
<br/><br/>
**`netsh interface ip set address name=`**`"Połączenie lokalne" `**`source=`**`dhcp`
<br/><br/>
**`netsh interface ip set dns`**` "Połączenie lokalne" `**`source=`**`dhcp`
<br/><br/>
**`netsh interface ip show config`**
<br/><br/>
**`netsh -c interface dump > `**`c:\lokacja1.txt ` //zapisanie
<br/><br/>
**`netsh -f`**` c:\lokacja1.txt `  //odczytanie