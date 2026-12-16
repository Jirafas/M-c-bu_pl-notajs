# M-c-bu_pl-notajs

Mācību plānotājs C++

# Risinājuma apraksts.
Mācību plānotājs ir lietotne valodā C++, kas palīdzēs studentam vai kaut kādam skolēnam organizēt studiju/mācību procesu: pievienot mājasdarbus un eksāmenus pa priekšmetiem, sekot līdzi to izpildes statusam.

# Projekta uzstādīšana.
Es izmantošu c++ kompilatoru, izveidōšu rīkus projekta būvēšanai un izmantošu Virtual Stuido Code.

# Rīku un bibliotēku saraksts.
Izmantošu c++ OOP principus tādus kā: klases, mantošana, inkapsulācija.
• <fstream>: datu saglabāšanai un ielādei no teksta faila.
• <stdexcept>: kļūdu apstrādei (try/catch bloki) nepareizas lietotāja ievadei.

# Plānotā arhitektūras diagramma un paskaidrojums.
Programma būs sadalīta vairākos loģiskus .h un .cpp failos, izmantojot 4 klases un mantošanu:
1. bāzes klase ar kopīgajiem laukiem un metodēm.
2. Planotajs: galvenā pārvaldības klase priekš uzdevumu peivienošanas, dzēsēšanai. 
• utils.h / utils.cpp: atsevišķs modulis failu apstrādei, kā arī pārbaudei (try/catch).

# MI izmantošana
Projekta sagatavošanas un plānošanas posmā kā mācību un konsultāciju palīglīdzeklis tika izmantots Google Gemini:
1. projekta idejas strukturēšanai un OOP arhitektūras (klašu mantošanas) plānošanai;
2. README.md dokumentācijas struktūras izveidei.
3. Atsevišķu kodu fragmetācijam, piemēram, labošanai, skaidrojumam vai koda stila mainīšanai.
   
# Idejas turpmākiem uzlabojumiem (pēc pamata versijas pabeigšanas)
• Uzdevumu filtrēšana un kārtošana pēc priekšmeta vai izpildes termiņa.
• Krāsaina teksta izvade terminālī pārskatāmākam statusu attēlojumam.
• Statistika sadaļa par kopējo izpildītu un atlikušu uzdevumu skaitu.
