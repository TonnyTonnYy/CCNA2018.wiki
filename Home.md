Welcome to the CCNA2018 wiki!

Przydatne linki :
https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/command/reference/cf_book/cf_s1.html
http://chennaicisco.blogspot.com/2013/01/how-to-assign-password-for-privileged.html
https://www.cisco.com/c/en/us/td/docs/ios/12_2/security/configuration/guide/fsecur_c/scfpass.pdf
http://learn-networking.com/network-design/configure-a-router-with-packet-tracer
http://www.ncat.co.uk/net_lib/ncat%20ccna%20cheat%20sheet.pdf
https://supportforums.cisco.com/t5/lan-switching-and-routing/how-to-find-packet-tracer-commands/td-p/2506814

**`enable`** // otwarcie trybu uprzywilejowanego

**`disable`** // zamknięcie trybu uprzywilejowanego

**`configure terminal`** // otwarcie trybu konfiguracyjnego  

**`interface`** ... // otwarcie edycji interfejsu ( f0/0=fastEthernet0/0 )

**`hostname`**` nazwa` // nadania nazwy "nazwa" hostowi

**`no ip domain-lookup`** // wyłączenie przeszukiwania DNS

////////zamiennik wyłączenia przeszukiwania DNS<br>
**`line`**` con 0`<br>
 **`transport preferred`**` none`   // wyłącza przeszukiwanie DNS na danej linii jeżeli wpiszemy błędną komendę, ale nadal pozwala nam na przeszukanie przy pomocy komendy telnet//<br>
**`line`**` aux 0`<br>
 **`transport preferred`**` none`<br>
**`line`**` vty 0 4`<br>
 **`transport preferred`**` none`
///////////

*//////////////////

**`enable secret`**` haslo` // tu haslo jest zakodowane

**`enable password`**` cisco` //tu haslo jest normalnym tekstem

**`service password-encryption`** //zakodowuje wszystkie widoczne hasła znajdujące się w pliku konfiguracyjnym

///////ustawianie haseł 
np. 

**`line`**` con 0` //wejście do edycji danej linii <br>
**`password`**` haslo`<br>
**`login`** // powoduje że nasze hasło staje się aktywne<br>
**`exit`**<br>

**`line`**` vty 0 4`<br>
**`password`**` cisco`<br>
**`login`**<br>
**`exit`**<br>

*///////////////////////

**`banner motd $ .... $`** // ustawienie wiadomości "powitalnej", tekst wpisujemy pomiędzy dolary

*/////konfiguracja interfejsu<br>

**`int`**` f0/0`<br>
**`ip address`**` 192.168.1.69 255.255.255.0` //ustawienie IP i maski<br>
**`ip deafult-gateway`**` 192.168.1.1` // ustawienie bramy domyślnej<br>
**`description`**` Connected to PC1` // opis portu<br>
**`speed`**` 100` // ustalenie prędkości interfejsu na 100Mb/s<br>
**`duplex full`** // ustawienie pracy w trybie full-duplex<br>
**`switchport access`**` vlan 11`  //ustawiamy vlan przez który będzie można konfigurować interfejs<br>
**`no shutdown`** //włączenie interfejsu<br>
**`shutdown`** //wyłączenie interfejsu<br>
 
*////////////////////////////

**`show run`** (show running-config) // pokazuje konfigurację przechowywaną w DRAM (ulotna dopóki nie zapiszemy)

**`show startup-config`** // pokazuje konfigurację przechowywaną w NVRAM (nieulotna)

**`show version`** // pokazuje wersję IOS oraz kilka innych informacji

**`show clock`** //pokazuje zegar

**`show users`** //pokazuje zalogowanych użytkowników

**`show history`** //pokazuję historię wpisanych komend (domyślnie 10)

**`show arp`** //wyświetla tablicę arp

***ARP** - protokół sieciowy który zarządza tablicą ARP zawierającą pary adresów sieciowwych i przypisanych do nich adresów fizycznych (IP i MAC)

**`show vlan`** // wyświetla wszystkie aktywne vlan'y

**`show interface`** ... // wyświetla status interfejsu

**`show mac address-table`** // wyświetla tablicę adresów MAC<br>
**`clear mac address-table dynamic`**

**`show ip interface brief`** // wyświetla listę interfejsów wraz z ich podstawowymi właściwościami

**`show ip route`** // wyświetlenie tablicy routingu

**`copy running-config startup-config`** //zapisuje naszą konfigurację do pamięci nieulotnej NVRAM

**`erase startup-config`** //wymazuje pamięć NVRAM

**`reload`** // reset urządzenia







