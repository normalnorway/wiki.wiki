<!-- TODO
http://en.wikipedia.org/wiki/List_of_SIP_software#Clients
http://en.wikipedia.org/wiki/List_of_SIP_software#Mobile_clients

http://en.wikipedia.org/wiki/Open_Whisper_Systems

http://www.linphone.org/user-guide.html

Note: Redphone/Signal is not SIP compatible?

Video som viser oppsett og bruk.

Telefonkonferanser. Forklar og vis bruk.

Eget avsnitt om sikkerhet/kryptering. Hvilke klienter støtter. Hvordan skru på.

Linphone støtter t.o.m. at man kan ringe direkte fra nettleseren. Jeg
har ikke testet dette, men prøv det gjerne ut du: http://web.linphone.org
Men merk: *Due to Google Chrome NPAPI plugin withdrawal, linphone-web
preferred browser is Firefox.
http://www.linphone.org/technical-corner/linphone-web/overview

SFLphone: Er skriptbar (f.eks. med Python?). Har t.o.m.
kommandolinje-grensesnitt.

# Android clients
CSipSimple  http://nightlies.csipsimple.com/stable/
RedPhone

# iOS clients
RedPhone / Signal
-->


IP Telefoni
===========

SIP er en åpen standard for overføring av lyd, video og tekstmeldinger
i sanntid over internett.

Normal har valgt å bruke SIP-protokollen til IP-telefoni. SIP er en
åpen standard og er bedre støttet enn alternativene.
I teorien kan du bruke ett hvilket som helst program eller enhet som
støtter SIP, men i praksis kan det være kompabilitetsproblemer.

Eksempel på sip-adresser: sip:post@normal.no, sip:+4799325961 og
sip:normal-navn@sip.linphone.org


**Hvordan komme i gang?**

Dette er en kort guide for å komme i gang. Du finner mere informasjon
lenger ned i dokumentet.

1. Du trenger en sip-konto. Kontakt <post@normal.no> eller klikk på
   en av lenkene under og registrer en selv.
2. Last ned en klient og konfigurer den (det finnes mange å velge blant).
3. Alt klart. Du kan prøve å ringe <a href="sip:post@normal.no">
   sip:post@normal.no</a>.

Har du registrert kontoen din selv og vil at folk skal kunne ringe deg
på sip:navn@normal.no, ta kontakt så kan det ordnes.

Ønsker du å ringe vanlige fast- eller mobilnummer, er dette en
tjeneste som må kjøpes. Du kan kjøpe ringeminutter fra f.eks.
diamondcard.us. De tar til og med PayPal.


## SIP-Konto

Normal har ingen egen sip-server. Vi bruker [Linphone][] som er gratis.
Andre gratis alternativer er [Ekiga][], [OpenRCS][], m.fl.

[Linphone]: http://www.linphone.org/free-sip-service.html
[Ekiga]: https://ekiga.im/?page=register
[OpenRCS]: https://www.openrcs.com/r01/


## Klient

Du må installere en sip-klient. Det er programmet du bruker for å ringe
og motta samtaler.

I teorien spiller det ingen rolle hvilken sip-klient man bruker,
men i praksis er det noen som ikke virker eller krever spessielt
oppsett.

**Disse er testet og virker:**

* [Linphone](http://www.linphone.org/)
  Støtter: Linux, Windows, Android, Mac, iPhone/iPad
* [SFLphone](http://sflphone.org/)
  Støtter: Linux, Android

**Disse er testet og virker _ikke_ med standard oppsett:**

* [Ekiga](https://ekiga.im/)
  Støtter: Linux, Windows, Android?

*Merk*: Ekiga vil ikke registrere seg hos Linphone sin sip-server.
Du må derfor registrere en Ekiga-konto og bruke den.
XXX virker nå!! Eller var det motsatt?!? JA!! :)


### Konfigurasjon

Dette gjelder for Linphone. (Smartphone-utgaven er nok annerledes.)

Når du starter Linphone for første gang kommer du til en veiviser.

Velg «I have already a sip account and I just want to use it».

Fyll så inn navn og passord for din sip-konto. Det har du fått tilsendt
fra Normal.

    Username: normal-[navn]
    Password: [passord]
    Domain: sip.linphone.org
    Proxy:

(Veiviseren kan også startes slik; Meny: Options --> Preferences og
velg «Manage SIP Accounts». Klikk på «Wizzard».)


### Smarttelefoner og nettbrett

Har ikke testet på disse platformene.

Så spør noen du kjenner eller gå til app-butikken og prøv noen av disse
søkeordene (én-og-én): sip, voip, softphone, ip telephony

Har du annbefaling til gode/dårlige klienter? Klikk «Edit»-knappen oppe
til høyre og del dine erfaringer.



## Litt om de forskjellige klientene

### Linphone

Annbefalt. Støtter alle platformer. Funksjonsrik.

Minus: Stygt grensesnitt på Windows.

Pluss: Utmerket til feilsøking. Har debug-vindu som viser alle
sip-meldingen som blir sendt og mottatt.


### Ekiga

Ser ut til å fungere best under Windows, men se merknad over.


### SFLphone

Liten og moderne. Men ikke så funksjonsrik som de andre. (Men dette
er funksjoner du _ikke_ trenger!)

Dette er klienten jeg foretrekker til daglig bruk på Linux.



## Chat

SIP støtter også å sende tekstbaserte meldinger. De fleste sip-klienter
har denne funksjonen. Dessverre støttes ikke gruppe-chat ut av boksen.



## Hvorfor ikke Skype?

Se <http://en.wikipedia.org/wiki/Skype#Security_and_privacy>

Ingen 64-bit støtte.

Skatte-unndragelse

Riktig spørsmål er: Hvorfor Skype?



Teknisk beskrivelse
===================

For å kunne ringe sip:[navn]@normal.no må man enten ha egen sip-server,
få sip-leverandøren sin til å levere en slik tjeneste, eller bruke en
omdirigerings-tjeneste som f.eks. SipCloak.org.

Normal har valgt å bruke <http://www.sipcloak.org/> med følgende
konvensjon:

    [bruker]@normal.no => normal-[bruker]@sip.linphone.org

*Eksempel:*

    $ host -t srv _sip._udp.normal.no
    _sip._udp.normal.no has SRV record 10 10 5060 server.sipcloak.org.

    $ host -t txt sip-torkel.normal.no
    sip-torkel.normal.no descriptive text "normal-torkel@sip.linphone.org"

VIKTIG: SipCloak har følgende brukerbetingelser:

> It's free, it's not likely to fail, but you accept it's a best effort
> service and that you can't hold us responsible for any problems.

Ulempe: Jeg er usikker på om sipcloak.org støtter kryptering. Dvs. selve
samtalen er kryptert (hvis skrudd på i klienten), men ikke metadataene.
Altså; hvem man ringer, når og samtalens varighet. Er dette et problem,
ring til den underliggende sip-adressen. Altså: Istedenfor å ringe
frode@normal.no, ringer du normal-frode@sip.linphone.org.
@todo sniff, sniff

Merk: server.sipcloak.org befinner seg på den andre siden av kloden;
rettere sagt New Zealand. Dette er ikke noe stort problem siden
SipCloak er en «[redirect service][]» og _ikke_ en «[proxy service][]»,
og deltar derfor ikke i rutingen av selve samtaletrafiken.

[redirect service]: http://en.wikipedia.org/wiki/Session_Initiation_Protocol#Redirect_server
[proxy service]: http://en.wikipedia.org/wiki/Session_Initiation_Protocol#Proxy_server


## Mere informasjon
- <http://web.uct.ac.za/depts/commnetwork/eee5026/note/eee526-06-640sip_introduction.pdf>
- <https://www.ietf.org/rfc/rfc3261.txt>
