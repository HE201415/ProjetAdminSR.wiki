# sudo docker pull cleardevice/docker-cert-asterisk13-ubuntu

# sudo mkdir /srv/docker/asterisk

# sudo docker run -d --name asterisk --restart=always --privileged -p 5060:5060 -p 5060:5060/udp -p 8000-8100:8000-8100/udp -v /srv/docker/asterisk/:/etc/asterisk cleardevice/docker-cert-asterisk13-ubuntu


# sudo nano /srv/docker/asterisk/extensions.conf
[general]
static=yes
writeprotect=no
hasvoicemail=yes
callwaiting=yes
transfer=yes
[public]
exten => contact,1,GoTo(utilisateurs,102,1)
[utilisateurs]
exten => 102,1,Dial(SIP/100)

# sudo nano /srv/docker/asterisk/users.conf 
[default](!)
type=friend
host=dynamic
dtmfmode=rfc2833
secret=secret
[100](default)
fullname=Secretaire SECRETAIRE
username=secretaire
# sudo nano /srv/docker/asterisk/sip.conf 
[general]
allowoverlap=yes
tcpenable=no 
udpbindaddr=0.0.0.0 
transport=udp 
srvlookup=yes
language=en
externip=149.202.63.164

# sudo nano /srv/docker/asterisk/rtp.conf 
[general]
rtpstart=10000
rtpend=10099
