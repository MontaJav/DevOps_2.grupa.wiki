## Vispārigi
Šeit atrodas nepieciešamā informācija, norādes un saites, kas jums palīdzēs iepazīties ar šī projekta izstrādes procesu.

[Definition of Ready (DoR)](https://github.com/MontaJav/DevOps_2.grupa/wiki/Definition-of-Ready): Šī lapa apraksta projekta "Definition of Ready", kas satur nosacījumus, kas jāizpilda, lai uzskatītu uzdevumu par gatavu darbam.\
[Definition of Done (DoD)](https://github.com/MontaJav/DevOps_2.grupa/wiki/Definition-of-Done): Šī lapa apraksta projekta "Definition of Done", kas satur nosacījumus, kas jāizpilda, lai uzdevums tiktu uzskatīts par pabeigtu.\
[Acceptance criteria (AC)](https://github.com/MontaJav/DevOps_2.grupa/wiki/Acceptance-criteria): Šī lapa apraksta projekta "Acceptance criteria", kāds rezultāts tiek sagaidīts uzdevuma lai novērtētu, vai uzdevums ir izpildīts. 

## Darbs ar zariem (branching)
Darbs komandā notiek github, kur tiek strādāts zaros (branches).\
Gala darba versija ir redzama galvenajā zarā (branch) - main.\
Katrs komandas dalībnieks savu uzdevumu veic atseviškā zarā (branch). Zaru nosaukums tiek veidots pēc principa: <functionality_name>. \
Kad uzdevums pabeigts, tad tas tiek pievienots pie main zara. 


## Dokumentācija
Šeit ir saites uz svarīgiem dokumentiem un resursiem, kas jums var noderēt, strādājot ar šo projektu:

[README](https://github.com/MontaJav/DevOps_2.grupa/blob/main/README.md): Galvenais README fails, kas sniedz visaptverošu aprakstu par projekta repozitoriju un tā mērķiem.\
[Dizaina vadlīnijas](https://github.com/MontaJav/DevOps_2.grupa/wiki/Dizaina-vadl%C4%ABnijas): Šī lapa ietver norādes par projekta dizainu, tostarp krāsu paleti, tipogrāfiju un vizuālo identitāti.

## Projekta statuss


| Projekta posms| Statuss | Komentārs |
| ------------- | ------------- | ------------- |
| 1. Plānošana  |  ✅   | [Plānošanas dokumentācija pieejama šeit](https://github.com/MontaJav/DevOps_2.grupa/wiki/Pl%C4%81no%C5%A1anas-posms) |
| 2. Izstrāde | In progress  | [Izstrādes dokumentācija pieejama šeit](https://github.com/MontaJav/DevOps_2.grupa/wiki/Izstr%C4%81des-posms) |
|3. Testēšana | TBC  |  | 
| 4. Uzturēšana| TBC  | |

## Noderīgas saites


1. Šeit ir pieejamie resursi, kas tika izmantoti bildēm ar bezmaksas(cc0) licenzi:
* [https://momenti.lv/#dzivnieks](https://momenti.lv/#dzivnieks)
* [https://pixabay.com/images/search/zoo/](https://pixabay.com/images/search/zoo/)

2. Informācija par html/css: https://www.w3schools.com/html/default.asp

## Arhitektūras zīmējums

![arhitekt](https://github.com/user-attachments/assets/6068b753-c893-498e-a81e-63dd4644f1c1)

## AWS dokumentēšana

### EC2 instances

Izveidojām EC2 instanci(VM)
![image](https://github.com/user-attachments/assets/212326b7-5fff-40a7-99e8-c0275c987bb9)

Veidojot instanci, izvēlējāmies Ubuntu Operētājsistēmu - Ubuntu Server 24.04 64-bit
Instances tipu izvēlējāmies t2.micro

Nācās izveidot jaunu "Key pair name".
Mūsu gadījumā nosaucām viņu "Zoo_Key_DevOps"

Izvēloties "Firewall (security groups)" izveidojām jaunu Security group - "DevOps - ZooSecGroup2"
Vietu uz virtuālā diska atstājām kā default - 8GB gp3
![image](https://github.com/user-attachments/assets/fbe83000-9d4d-4853-8fac-551adafa3954)
![image](https://github.com/user-attachments/assets/47d5c926-9b94-4757-8b3c-dad647f949cd)

Augstāk redzamajā screenšotā var redzēt ka būtu noderējis zināt, ka ir jāizvēlas "Auto-assign public IP", lai nebūtu tālā problēmu ar DNS piesaisti ar Route 53 kur Public IPv4 adrese ir nepieciešama.

### AWS Route 53

Iekš Route 53 izveidojām "Hosted zone"

![image](https://github.com/user-attachments/assets/4fa223ac-912c-45cd-b63e-5ba2e6239d53)

Pēc Hosted zone izveides pievienojām domēnu ar savu iepriekš-izveidoto publisko IPv4 adresi (skatīt screenšotu zemāk):
![image](https://github.com/user-attachments/assets/257e5792-6cc8-4455-98e5-a885c849edca)

### IAM Access

Lai citiem grupas biedriem būtu pieeja AWS instancei mēs izveidojām CLI Piekļuves atslēgas

![image](https://github.com/user-attachments/assets/23217570-7015-41e6-916f-de420cc5dd9c)
![image](https://github.com/user-attachments/assets/f7e373c1-f10d-4d8a-bc8b-7d03bb2175a0)

Grupas dalībniekiem varēja pieslēgties AWS ar izveidoto AWS Access key un Secret access key ar AWS CLI palīdzību.

### Izaicinājumi vai problēmas AWS setup laikā

Vides izveidošanā bija šis un tas bet nekas tāds kas būtu labojams no mūsu (end-user) puses.
Jaunas vides izprašana un informācijas pētīšana
Ar komandas atbalstu viss bija "čiki-puki"