### Installation : 

apt-get install asterisk

### Configuration du fichier sip.conf : 
//https://github.com/HE201415/ProjetAdminSR/blob/master/VoIP/sip.conf
sudo cp /etc/asterisk/sip.conf /etc/asterisk/sip.conf.orig
vi /etc/asterisk/sip.conf
[general]
language=en
port=5060
bindaddr=0.0.0.0
srvlookup=yes

### Configuration du fichier extensions.conf :
//https://github.com/HE201415/ProjetAdminSR/blob/master/VoIP/extensions.conf
extensions.conf
[general]
static=yes
writeprotect=no
clearglobalvars=no

[secretaire]
; secretaire peut appeler xXXX. Après 30 secondes, voicemail.
exten => _1XXX,1,Dial(SIP/${EXTEN},30)
exten => _1XXX,2,VoiceMail(${EXTEN}@secretaire)
exten => _2XXX,1,Dial(SIP/${EXTEN},30)
exten => _2XXX,2,VoiceMail(${EXTEN}@secretaire)
exten => _3XXX,1,Dial(SIP/${EXTEN},30)
exten => _3XXX,2,VoiceMail(${EXTEN}@secretaire)
exten => _4XXX,1,Dial(SIP/${EXTEN},30)
exten => _4XXX,2,VoiceMail(${EXTEN}@secretaire)
exten => _5XXX,1,Dial(SIP/${EXTEN},30)
exten => _5XXX,2,VoiceMail(${EXTEN}@secretaire)

[service_comptable]
; service_comptable peut appeler xXXX. Après 30 secondes, voicemail.
exten => _1XXX,1,Dial(SIP/${EXTEN},30)
exten => _1XXX,2,VoiceMail(${EXTEN}@service_comptable)
exten => _2XXX,1,Dial(SIP/${EXTEN},30)
exten => _2XXX,2,VoiceMail(${EXTEN}@service_comptable)
exten => _3XXX,1,Dial(SIP/${EXTEN},30)
exten => _3XXX,2,VoiceMail(${EXTEN}@service_comptable)
exten => _4XXX,1,Dial(SIP/${EXTEN},30)
exten => _4XXX,2,VoiceMail(${EXTEN}@service_comptable)
//exterieur + 2 numeros


[commerciaux]
; commerciaux peut appeler 1XXX. Après 30 secondes, voicemail
exten => _1XXX,1,Dial(SIP/${EXTEN},30)
exten => _1XXX,2,VoiceMail(${EXTEN}@x)

[ouvriers]
; ouvriers peut appeler 1XXX. Après 30 secondes, voicemail
exten => _1XXX,1,Dial(SIP/${EXTEN},30)
exten => _1XXX,2,VoiceMail(${EXTEN}@x)

exten => _5XXX,1,Dial(SIP/_1XXX,20) ; redirection vers la secretaire quand l'ouvrier appelle le directeur

[direction]
; direction peut appeler 1XXX. Après 30 secondes, voicemail
exten => _1XXX,1,Dial(SIP/${EXTEN},30)
exten => _1XXX,2,VoiceMail(${EXTEN}@x)

//https://github.com/HE201415/ProjetAdminSR/blob/master/VoIP/voicemail.conf
//X001 => password, nom
voicemail.conf
[general]
format=wav49|gsm|wav
maxsilence=10
silencethreshold=128
maxlogins=3
maxmsg=100
maxsecs=900
sendvoicemail=yes

[secretaire]
1001 => 1234, secretaire

[service_comptable]
2001 => 1234, comptable1
2002 => 1234, comptable2

[commerciaux]
3001 => 1234, commercial1
3002 => 1234, commercial2

[ouvriers]
4001 => 1234, ouvrier1
4002 => 1234, ouvrier2

[direction]
5001 => 1234, directeur





http://denisrosenkranz.com/tuto-installer-et-configurer-asterisk-sous-debian-6-et-ubuntu/

//prepa

mkdir /usr/src/asterisk
cd /usr/src/asterisk

//installation

wget http://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-10.7.0.tar.gz
tar xvzf asterisk-10.7.0.tar.gz
cd asterik-asterisk-10.7.0
./configure
make menuselect

//sip.conf
[general]
language=fr
port=5060
bindaddr=0.0.0.0
srvlookup=yes
localnet=79.137.39.3

//users.conf
[general]
hasvoicemail = yes
hassip = yes
hasiax = yes
callwaiting = yes
threewaycalling = yes
callwaitingcallerid = yes
transfer = yes
canpark = yes
cancallforward = yes
callreturn = yes
callgroup = 1
pickupgroup = 1
nat = yes
 
[6001]
type=friend
host=dynamic
dtmfmode=rfc2833
disallow=all
allow=ulaw
fullname = John DOE
username = jdoe
secret=secret
context = work
 
[6002]
type=friend
host=dynamic
dtmfmode=rfc2833
disallow=all
allow=ulaw
fullname = Albert DUPONT
username = adupont
secret=secret
context = work

//extensions.conf
[general]
static=yes
writeprotect=no
clearglobalvars=no
[globals]
CONSOLE=Console/dsp                             ; Console interface for demo
IAXINFO=guest                                   ; IAXtel username/password
TRUNK=DAHDI/G2                                  ; Trunk interface
TRUNKMSD=1                                      ; MSD digits to strip (usually 1 or 0)
 
[work]
exten => _6XXX,1,Dial(SIP/${EXTEN},20)
exten => _6XXX,2,Hangup()


CSipSimple (android) -> X-LITE (windows)

X-LITE:
Account Name : SIP
User ID: 6001
Domain: 192. . .
Password: secret
Display name: John DOE
Authorization name: 6001





asterisk -rx reload