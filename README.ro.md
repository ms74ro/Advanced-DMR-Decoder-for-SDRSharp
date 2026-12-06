# DMR Decoder pentru SDR#

Decodor DMR (ETSI TS 102 361) pentru SDR#. Funcționează cu orice sursă SDR# (Airspy, RTL-SDR, SDRplay, SpyServer, înregistrări IQ), pentru că decodează canalul pe care SDR# l-a acordat și filtrat deja, nu dispozitivul în sine.

Versiunea în engleză: [README.md](README.md).

Doar versiune binară: codul sursă nu este publicat.

Acesta este un plugin independent, făcut de un terț, pentru SDR#. Nu este creat, certificat sau recomandat de Airspy.

## Capturi

Ferestrele proprii ale pluginului, desenate de plugin cu date de exemplu (fără semnal real; numele stațiilor sunt fictive). În SDR# urmează tema SDR#.

![Fereastra pluginului](docs/images/panel.png)

![Lista DMR Calls cu rânduri de control](docs/images/events.png)

![Fereastra DMR Signal](docs/images/signal.png)

## Funcții

- **Demodulare 4FSK:** discriminator FM, filtru RRC (0,2) și sincronizare pe cuvintele de sync BS, MS și Direct Mode TS1/TS2. Polaritatea e detectată automat.
- **Ambele sloturi (TS1/TS2):**
  - pe repetoare, numărul slotului se ia din CACH (verificat pe o înregistrare de repetor, vezi mai jos);
  - în Direct Mode se ia din sync;
  - transmisiile stațiilor mobile (MS) nu au număr de slot și apar ca „Slot A/B”.
- **Apeluri:**
  - citite din Voice LC header, embedded LC (late entry) și terminator;
  - ID sursă și destinație, grup sau privat, Color Code;
  - criptarea, detectată din PI header și din bitul privacy.
- **Voce AMBE+2 prin mbelib:**
  - audio pe slotul ales (Auto/TS1/TS2), cu AGC, prin calea RAW a SDR#, sau în modul NFM când e bifat **Voice in NFM**;
  - apelurile criptate nu sunt redate;
  - un burst de voce lipsă în timpul unui apel e completat prin repetarea ultimului cadru de voce valid, ca sunetul să-și păstreze ritmul (măsurat: o stație nu emite nimic într-un burst de voce la fiecare 1,08 s, cu sau fără DCDM și la orice putere, câte 60 ms); **Voice Frames** din **DMR Signal** arată câte cadre au fost repetate.
- **Talker Alias** (formatele 7 biți, ISO-8859, UTF-8, UTF-16) din embedded LC, afișat după ce e complet (verificat cu o singură stație, vezi mai jos), și **GPS** (**neverificat**: n-a existat semnal de test).
- **Date pe pachete:**
  - data header plus blocuri de rată 1/2 și 3/4 (trellis), cu verificare CRC-9 și CRC-32;
  - IPv4/UDP: mesaje text (portul 4007, verificat) și poziții LRRP (portul 4001, **neverificat**).
- **Numele stațiilor:** indicativ, prenume și țară lângă fiecare ID DMR, dintr-un fișier RadioID `user.csv`.
- **Mesaje de control:**
  - Short LC din CACH-ul repetoarelor, listat când se schimbă: Null, Activity Update (activitatea fiecărui slot și hash-ul de 8 biți al adresei), alte coduri în hex (Null și Activity Update cu voce de grup și idle verificate pe semnal real, un repetor care trimite Null pe ambele sloturi cât timp nu e niciun apel);
  - Preamble CSBK (destinație, sursă, de grup sau privat, blocuri care urmează; verificat pe semnal real cu mesaje text private și de grup);
  - alte CSBK și antete MBC, cu octeții în hex, listate când se schimbă. CSBK-urile standard apar cu nume: CT_CSBK (Channel Timing, trimis după fiecare emisie de o stație cu DCDM activ, văzut pe semnal real), UU_V_Req, UU_Ans_Rsp, NACK_Rsp, BS_Dwn_Act și cele Tier III C_ALOHA, C_AHOY, C_ACKD, C_BCAST, P_CLEAR (nume din specificație, **neverificate**). Celelalte apar ca opcode și feature set, cu numele producătorului când feature set-ul e în lista înregistrată (Motorola, Hytera, Tait, JVCKenwood, Vertex Standard, Kirisun și altele; doar Motorola a fost văzut pe semnal real, celelalte nume sunt **neverificate**). LC-urile embedded cu feature set de producător nedecodat sunt listate la fel (opcode, FID, nume, octeți), când se schimbă.
- **Criptare:**
  - din antetul PI, ID-ul algoritmului (cu numele obișnuit: ARC4, DES, AES-128, AES-256) și ID-ul cheii (**neverificat**: n-a existat semnal de test cu antet PI);
  - vocea amestecată fără antet PI și fără vreun bit de criptare („basic privacy”): bursturile de voce cu EMB valid dar cu toate cadrele AMBE invalide sunt păstrate ca voce criptată; apelul continuă cu ID-urile lui, e marcat „Encrypted” și nu se redă nimic (măsurat pe o stație reală, cu criptarea activă);
  - LC-urile de voce cu feature set Motorola (FID 0x10) sunt citite ca cele standard (trimise de aceeași stație).
- **SNR pe simboluri** pentru fiecare apel (dB), afișat la sfârșitul apelului și scris în jurnal.
- **Taburi:** când se primește un apel sau un mesaj (un repetor fără apel, care trimite doar rânduri Short LC, nu contează), filele DMR Calls și DMR Signal sunt selectate în SDR#, dacă ferestrele sunt deschise; la 5 secunde după ultimul eveniment sau ultima voce revin filele selectate înainte, dacă între timp n-ai ales altă filă. Se poate opri cu **Select Tabs on Signal**.
- **Afișare pe waterfall:** apelul curent al fiecărui slot, într-o casetă lângă VFO, sus pe waterfall.
- **Jurnal de apeluri CSV:** start, durată, slot, CC, tip, sursă, destinație, alias, criptare, cadre de voce, BER, frecvență, plus numele stației sursă și, la apelurile private, al destinației.
- **Diagnostic de semnal:**
  - eroarea de frecvență (Hz), deviația simbolului +3 (Hz), corelația sync-ului;
  - procentul de biți corectați de FEC;
  - histograma nivelurilor de simbol („ochiul” 4FSK).
- **Trunking Tier III (neverificat: n-a existat un sistem Tier III pentru test):**
  - urmărește grant-urile de voce (PV/TV/BTV_GRANT) și retunează VFO-ul pe canalul de voce;
  - revine pe canalul de control după 2 s fără voce;
  - folosește un tabel LPCN→MHz și, opțional, un filtru de talkgroup-uri.

> **Funcții neverificate.** GPS / LRRP și trunking-ul Tier III sunt implementate după specificație și cod de referință, dar nu au putut fi testate pe semnal real. Este posibil să nu funcționeze sau să funcționeze doar parțial. Înregistrările cu astfel de semnale sunt binevenite.

Nu sunt implementate:

- **Capacity+:** protocolul e proprietar Motorola și nu am avut nici specificația, nici o înregistrare pe care să-l verific.
- **Date de rată 1:** n-am avut nici specificația așezării blocurilor, nici o înregistrare pe care s-o verific.
- **Blocurile de continuare MBC:** se listează doar antetul MBC.

## Ce a fost verificat

- **Codurile de corecție:** am verificat bit cu bit fiecare cod pe o înregistrare reală de pe SigID Wiki (MS, CC 13, apel de grup către TG 100 de la ID 22, plus un SMS de la 22 către 21). Am folosit un prototip Python, nu pluginul. Toate verificările au trecut:
  - Golay(20,8), QR(16,7), BPTC(196,96), Hamming 15/13/16, RS(12,9), CRC-CCITT, CRC-9, CRC-32;
  - trellis 3/4, embedded LC și așezarea biților AMBE (756 din 756 de cuvinte Golay valide).
- **Vocea:** toate cele 756 de cadre AMBE din înregistrare se decodează prin `mbelib.dll` cu 0 erori.
- **Pluginul în SDR#:** l-am rulat în SDR# pe aceeași înregistrare. Apelurile, mesajul text, audio-ul și diagnosticul s-au comportat cum trebuie.
- **Semnal live, direct mode:** apelurile pe TS1 și pe TS2 au fost decodate cu sunet, cu Color Code stabil și fără „Encrypted” fals; un mesaj text trimis de pe o stație a fost decodat corect; Voice in NFM și filtrul Audio Talkgroups au funcționat cum sunt descrise; Talker Alias-ul unei stații a fost decodat; pe o înregistrare de repetor (sursă BS) sloturile au apărut ca TS1/TS2 din CACH, cu Color Code stabil, iar un apel de grup a fost decodat cu ID-uri și cu sunet continuu.
- **Înregistrare de repetor, o reconstrucție care rupea sincronizarea fără o pierdere reală de semnal:** gazda retrimite `SampleRate` cu valoarea deja curentă (contractul ei: la fiecare pornire de flux și din nou la o schimbare de filtru, mod sau CW-shift), ceea ce reconstruia decodorul și, prin el, rupea sincronizarea DMR de fiecare dată, repetând un rând Short LC identic și, o dată, terminând un apel mai devreme, fără ID. O înregistrare a arătat aceeași valoare de 24 de biți a Short LC, neschimbată, de fiecare dată (176 din 176). Reparat prin sărirea peste reconstrucție când rata nu s-a schimbat de fapt.
- **Alte două înregistrări de repetor, cu aceleași rânduri Short LC repetate, cu reparația de mai sus deja activă:** un al doilea decodor, independent de plugin și resincronizat pe fiecare cuvânt de sincronizare găsit pe tot fișierul (fără deriva unui pas fix), a decodat aceleași fragmente CACH Short LC cu verificările Hamming(17,12,3)/paritate pe coloane/CRC-8 din plugin. Rândurile repetate au fost identice bit cu bit de fiecare dată, inclusiv octetul care rămâne invizibil în interfață cât timp TS2 e idle: stația retrimite chiar ea, repetat, Short LC-ul neschimbat pe durata apelului (comportament DMR normal, pentru resincronizare târzie), nu o eroare de decodare.
- **Rânduri „Call End” fără From/To:** cauza, urmărită în cod: un apel pornește la un burst de voce care trece testul de antet AMBE (`StartCall`, care golește `Source`/`Target`), dar nu primește niciun Link Control valid (embedded sau antet) până se termină apelul, așa că `EndCall` scrie orice au rămas `Source`/`Target`: 0. From/To arată acum „Unknown” pe un rând Call End în acest caz, în loc de gol.
- **Iconița de descărcare a Stations File lipsea după ce fișierul era șters:** reprodus prin ștergerea fișierului descărcat, dar păstrând setările (eticheta de server reținută tot se potrivea). Condiția iconiței compara doar etichetele, deci rămânea ascunsă: verificarea zilnică nu găsea nimic nou pe server, iar faptul că fișierul local lipsea pur și simplu nu intra deloc în acea verificare. Reparat: iconița apare acum și când fișierul configurat nu există pe disc, indiferent de etichetă.
- **Încă neverificate pe semnal real:**
  - Talker Alias de la alte stații și celelalte formate de caractere (a fost testată o singură stație);
  - GPS și LRRP;
  - ID-urile de algoritm și de cheie din antetul PI (n-a existat semnal criptat de test);
  - alte coduri Short LC în afară de Null și Activity Update, alte coduri de activitate în afară de idle și voce de grup, antetele MBC;
  - grant-urile Tier III și urmărirea lor;
  - numele adiționale de CSBK (C_ACKU, P_ACKD, P_ACKU, PD_GRANT_MI), numele Short LC Control/Payload Channel System Parameters (nu sunt decodate mai departe: layout-ul câmpurilor nu a fost confirmat), și numele de Feature Set ID (producător) altele decât Motorola (din lista ok-dmrlib).

## Instalare

1. Închide SDR#.
2. Copiază folderul `ms74ro.DMR` din arhivă în folderul `Plugins` al instalării tale SDR#. SDR# încarcă fiecare `*.dll` din `Plugins` și din subfoldere. Folderul conține pluginul (`SDRSharp.DMR.dll`), `mbelib.dll` și fișierele README.
3. Pornește SDR#. Pluginul este în submeniul **Plugins** al SDR#, listat ca `FFT : DMR Decoder`.

`mbelib.dll` este codecul vocal AMBE+2 (https://github.com/szechyjs/mbelib, licență ISC, nota de copyright în `mbelib-LICENSE.txt`). Fără el, pluginul decodează tot, mai puțin audio-ul. Vezi nota legală de la final despre brevete.

## Cum se folosește

### Ascultarea unui canal DMR (Airspy, RTL-SDR...)

1. Pornește SDR#, alege dispozitivul ca sursă și apasă **Play**.
2. Acordează VFO-ul pe centrul canalului DMR. Semnalul DMR are 12,5 kHz lățime și pe waterfall arată ca un bloc dens, pătrățos.
3. Pune modul **RAW** și lățimea filtrului la **12500 Hz**. Dacă vrei să rămâi în **NFM**, bifează **Voice in NFM** (vezi Setări).
4. Deschide **Plugins → FFT : DMR Decoder** și bifează **Enabled**.
5. Deschide panourile **DMR Calls** și **DMR Signal** cu cele două butoane cu iconițe din fereastra pluginului.
6. Urmărește starea de lângă **Enabled** (un singur rând scurt; ține mouse-ul pe ea pentru explicația completă). Sfaturile, când există, apar pe un al doilea rând, dedesubt:
   - **Select RAW mode:** modul nu e încă RAW (în NFM: bifează **Voice in NFM** sau treci pe RAW);
   - **(NFM)** după stare: vocea se aude în NFM (RAW e recomandat);
   - pe rândul 2, **NFM: untick Filter Audio**: Filter Audio din SDR# face vocea înfundată în NFM;
   - **Filter too narrow:** rata canalului e sub 12.000 S/s, pune filtrul la 12.500 Hz;
   - **No sync:** nu e găsit niciun semnal DMR. Verifică acordul, câștigul și eroarea de frecvență;
   - **Synchronised:** decodarea merge;
   - pe rândul 2, **no voice: mbelib.dll missing**: pune `mbelib.dll` lângă plugin;
   - pe rândul 2, **call log failed**: fișierul jurnalului nu poate fi scris (vezi tooltip-ul).
7. Dacă în **DMR Signal** valoarea **Frequency Error** rămâne peste aproximativ ±1 kHz, corectează PPM-ul dispozitivului în SDR#. Dongle-urile RTL-SDR fără TCXO au des nevoie de asta.

### Redarea unei înregistrări IQ

1. Ca sursă alege **Baseband File Player** (IQ File) și deschide fișierul `.wav`.
2. Apasă **Play**, apoi urmează pașii 2–6 de mai sus.

### Înregistrarea unui semnal pentru analiză

În SDR#, deschide pluginul **Recording**, alege **Baseband** și înregistrează 1–2 minute cât timp e trafic pe canal.

### Setări

| Setare | Ce face |
|---|---|
| **Enabled** | Pornește sau oprește decodorul. Starea apare în dreapta. |
| **Audio Slot** | Ce slot se aude. **Auto** redă primul apel care începe și rămâne pe el până se termină. **TS1/TS2** redă doar slotul ales; e util pe repetoare cu apeluri simultane pe ambele sloturi. |
| **Audio Talkgroups** | Se aud doar apelurile de grup către aceste grupuri, de exemplu `100, 200`. Gol = se aud toate apelurile. Apelurile private și cele către alte grupuri apar în continuare în **DMR Calls** și în jurnal, dar fără sunet. Separat de **Follow Talkgroups**. |
| **Ignore Talkgroups** | Apelurile de grup către aceste grupuri nu se aud niciodată, de exemplu `100, 200`. Gol = nu se ignoră nimic. Funcționează împreună cu **Audio Talkgroups** (un grup ignorat rămâne mut chiar dacă e listat și acolo). Apelurile ignorate apar în continuare în **DMR Calls** și în jurnal. Sunetul unui apel începe când grupul lui e cunoscut. |
| **Voice in NFM** | Implicit nebifat. Bifat, vocea decodată înlocuiește sunetul și în modul **NFM**, deci nu mai trebuie schimbat modul. Sunetul e înlocuit doar cât timp se decodează voce DMR (și 0,5 s după); în rest se aude sunetul NFM normal, deci stațiile analogice rămân audibile. Decodarea (apeluri, ID-uri, mesaje) merge în NFM oricum; doar vocea are nevoie de RAW sau de această bifă. RAW rămâne recomandat: în NFM, **Filter Audio** (de-emfaza SDR#) acționează și asupra vocii și o face înfundată, deci debifează-l. |
| **Auto Filter Audio (NFM)** | Implicit nebifat; disponibil când **Voice in NFM** e bifat. Debifează automat **Filter Audio** al gazdei cât timp se redă voce DMR (de-emfaza lui face vocea înfundată), și o bifează din nou după ce transmisia se termină. Cu această bifă activă, sfatul „untick Filter Audio” de pe al doilea rând nu mai apare. |
| **Mute DMR Idle in NFM** | Implicit nebifat; disponibil când **Voice in NFM** e bifat. În NFM, cât timp se recepționează un semnal DMR fără voce (un repetor care trimite pachete idle, date), se aude liniște în loc de bâzâitul semnalului digital. Audio-ul NFM revine la aproximativ 0,7 s după ce semnalul DMR se oprește, deci o stație analogică pe aceeași frecvență nu se aude cât timp semnalul DMR e prezent. În RAW e oricum liniște între apeluri. |
| **Call Log (CSV)** | Scrie câte o linie pentru fiecare apel terminat în fișierul din caseta de lângă bifă, implicit `doc\calls.csv`. Un drum relativ e socotit față de folderul de lucru al SDR#: folderul din care a pornit SDR#, unde e `SDRSharp.config` (cu profiluri, folderul profilului, de exemplu `Instances\Profile1\doc\calls.csv`), deci jurnalul implicit se mută odată cu profilul. Scrie un drum complet ca să-l ții în altă parte. Bifa și drumul se aplică la următoarea bifare a lui **Enabled**. |
| **Show Calls on Waterfall** | Implicit bifat. Arată apelul curent al fiecărui slot (talkgroup, sursă și numele stației) într-o casetă lângă VFO, sus pe waterfall. |
| **Stations File** | Implicit bifat; debifează ca să vezi doar ID-urile. Numele stațiilor din baza de date RadioID `user.csv` (de pe https://radioid.net/static/user.csv, aproximativ 17 MB), implicit `doc\user.csv`, relativ la fel ca jurnalul. Indicativul, prenumele și țara apar lângă fiecare ID DMR în **DMR Calls** și se scriu în jurnalul de apeluri. Fișierul se încarcă la bifarea **Enabled** și când se schimbă drumul; rândul de dedesubt arată câte stații s-au încărcat sau de ce nu s-a încărcat niciuna. Ca să încarci un fișier actualizat de la același drum, debifează și bifează **Enabled**. Un jurnal început înainte de versiunea 1.3.0 are un antet fără cele două coloane noi: începe un fișier nou de jurnal ca să-l ai. Lângă drum apare o dată pe zi o iconiță de descărcare, când se găsește pe server un fișier mai nou decât ultimul descărcat astfel; un clic îl descarcă și îl înlocuiește pe loc (cel vechi se șterge întâi). Restul timpului rămâne ascunsă, iar cât timp o verificare sau o descărcare rulează apare dezactivată, nu ascunsă, ca un clic să nu se piardă. |
| **Select Tabs on Signal** | Implicit bifat. Când se primește un apel sau un mesaj (un repetor fără apel, care trimite doar rânduri Short LC, nu contează), filele **DMR Calls** și **DMR Signal** sunt selectate în SDR# (dacă ferestrele sunt deschise); la 5 secunde după ultimul eveniment sau ultima voce revin filele selectate înainte, dacă între timp n-ai ales altă filă. |
| **Hide Short LC "Null"** | Implicit nebifat. Un repetor fără apel tot trimite din când în când un rând Short LC „Null” (cât de des depinde de repetor, unele o dată pe minut); bifează ca să nu mai apară în lista de mai jos (celelalte rânduri Short LC și Control nu sunt afectate). |
| **Follow Tier III Voice Grants** | Pe un canal de control Tier III, mută VFO-ul pe canalul de voce al fiecărui apel anunțat, apoi îl readuce după 2 s fără voce. |
| **Control Channel (Hz)** | Frecvența pe care revine. Dacă e 0 când pornești decodorul, se completează cu frecvența curentă. |
| **Channels (LPCN=MHz)** | Tabelul de canale pentru grant-uri, de exemplu `1=451.125, 2=451.150`. Fără el, grant-urile apar cu „frequency unknown” și VFO-ul nu se mută. |
| **Follow Talkgroups** | Doar pentru Tier III: urmărește doar grant-urile către aceste grupuri, de exemplu `100, 200`. Gol = urmărește toate grant-urile de voce. Nu filtrează sunetul. |
| **Natural Voice (experimental)** | Implicit debifat. Filtrează vocea decodată: taie zumzetul sub 120 Hz și bâzâitul aspru peste 3,4 kHz și adaugă puțină căldură în jur de 600 Hz, ceea ce face vocea sintetică AMBE+2 puțin mai fluidă. Două seturi de filtre la alegere, **Sel. I** (implicit: trece-sus 120 Hz, +2 dB la 600 Hz, trece-jos 3,4 kHz) și **Sel. II** (mai cald și mai moale: trece-sus 150 Hz, +3 dB la 450 Hz, −2 dB la 2,8 kHz, trece-jos 3,2 kHz); setările sunt în tooltip-uri. Limita de naturalețe o dă codecul (2.450 bit/s). |
| **Check for Updates** | Implicit debifat. O dată pe zi, cât timp **Enabled** este bifat, pluginul întreabă GitHub (github.com/ms74ro) care este ultima versiune și, dacă există una mai nouă, arată „(vX available)” lângă numărul versiunii, care duce atunci la pagina de descărcare. Nu se descarcă și nu se instalează nimic. Verificarea trimite o cerere web de pe calculatorul tău, de aceea este implicit oprită. |

### Panouri

- **DMR Calls:**
  - câte un rând pentru fiecare slot, cu apelul curent (grup sau privat, destinație, sursă, talker alias, criptare) și Color Code-ul;
  - lista de evenimente: apeluri, sfârșituri de apel cu durata, talker alias, poziții, mesaje text, pachete de date, grant-uri.
- **DMR Signal:**
  - **Frequency Error:** cât de departe e semnalul de VFO;
  - **Deviation:** nivelul simbolului +3, nominal 1.944 Hz;
  - **Sync Correlation:** cât de bine se potrivesc cuvintele de sync; 100 % înseamnă potrivire perfectă;
  - **Corrected Bits (FEC):** procentul de biți corectați de codurile de corecție;
  - **Age:** cât de vechi sunt valorile afișate;
  - **Symbol Levels:** histogramă care, la un semnal bun, are 4 vârfuri înguste și separate, la −3, −1, +1 și +3.

### Trunking Tier III

1. Acordează-te pe canalul de control al sistemului. În **DMR Calls** apare **Control**, iar grant-urile apar în listă pe măsură ce sosesc.
2. Notează numerele LPCN din grant-uri și completează tabelul **Channels** cu frecvențele lor.
3. Bifează **Follow Tier III Voice Grants**. Opțional, completează **Follow Talkgroups**.
4. VFO-ul trece pe fiecare apel anunțat, apoi revine pe **Control Channel** după 2 s fără voce.

## Notă legală

Decodarea vocii AMBE+2 cu mbelib poate fi restricționată de brevete sau de lege în unele țări, iar ascultarea comunicațiilor radio poate fi reglementată. Acest plugin este furnizat „ca atare”, fără nicio garanție. Îl folosești pe propriul risc și ești responsabil să respecți legile care se aplică acolo unde locuiești. Autorul nu este responsabil pentru modul în care este folosit, inclusiv pentru orice utilizare ilegală, și nici pentru pagubele sau pierderile rezultate din folosirea lui.
