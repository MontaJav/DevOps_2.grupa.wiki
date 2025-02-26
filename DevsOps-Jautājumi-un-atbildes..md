**Situācija 1:** DevOps speciālists strādā pie esošas lietotnes, kura izmanto dažādus AWS resursus un
pakalpojumus. Viņam ir jāpārbauda, vai visi attiecīgie resursi ir konfigurēti ar atbilstošo AWS CLI
versiju, lai nodrošinātu, ka visi attālinie skripti un procesi darbojas pareizi.

**Jautājums:** Kādi soļi jāveic DevOps speciālistam, lai pārliecinātos, ka visi AWS resursi ir konfigurēti
pareizi un izmanto piemērotu AWS CLI versiju, nodrošinot attālinu skriptu un procesu pareizu
darbību?
**Risinajums:**
DevOps speciālistam jāveic šādi soļi, lai nodrošinātu, ka visi AWS resursi ir konfigurēti ar atbilstošo AWS CLI versiju:
1. Pārbaudīt AWS CLI versiju:
* Komandā ```aws --version ``` var pārbaudīt pašreizējo instalēto AWS CLI versiju.
* Ja versija ir novecojusi, DevOps speciālistam jāveic AWS CLI atjaunināšana, izmantojot: ``` pip install --upgrade awscli```
* Ja tiek izmantots AWS CLI v2, to var lejupielādēt no AWS oficiālās mājaslapas vai izmantojot pakotņu pārvaldniekus (piemēram, brew MacOS, apt Ubuntu).
2. Pārbaudīt, vai atbilstoša versija ir instalēta visos attālinātajos serveros:
* Ja tiek izmantoti vairākas mašīnas, DevOps speciālists var izpildīt komandu ```aws --version``` katrā no tām, lai pārliecinātos, ka visi sistēmas serveri izmanto piemērotu versiju.
3. Automatizēt versijas pārbaudi:
* Lai nodrošinātu konsekventu CLI versijas izmantošanu, var izveidot automatizētus skriptus, kas regulāri pārbauda CLI versijas un sūta brīdinājumus, ja nepieciešams atjauninājums.
4. Pārbaudīt attālinātos skriptus:
* Ja tiek izmantoti skripti, DevOps speciālistam jānodrošina, ka tie tiek izmantoti saskaņā ar jaunāko CLI versiju un darbojas pareizi ar šo versiju, bez veco funkciju vai parametrus izmantošanas.

**Situācija 2:** DevOps speciālists pievienojas jūsu komandai, un viņam ir nepieciešams izveidot savu
vietējo konfigurāciju AWS CLI, lai varētu sazināties ar AWS resursiem un pakalpojumiem.
**Jautājums: ** Kādi soļi būtu jāveic jaunajam DevOps speciālistam, lai izveidotu vietējo AWS CLI
konfigurāciju un nodrošinātu veiksmīgu mijiedarbību ar AWS resursiem un pakalpojumiem?
**Risinājums:**
Jaunajam DevOps speciālistam jāveic šādi soļi, lai izveidotu vietējo AWS CLI konfigurāciju un nodrošinātu veiksmīgu mijiedarbību ar AWS resursiem:
1. Instalēt AWS CLI:
* Ja AWS CLI vēl nav instalēts, jādodas uz AWS oficiālo vietni un jāinstalē AWS CLI v2 [šeit:](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-version.html).
2. Izveidot AWS konfigurāciju:
* Lai konfigurētu AWS CLI, DevOps speciālistam jāpārbauda AWS Access Key ID un AWS Secret Access Key. Pēc tam jāveic konfigurācijas komanda:
```aws configure ```
Norādiet:
```
AWS Access Key ID
AWS Secret Access Key
Default region name (mūsu gadījumā, us-east-2)
Default output format (mūsu gadījumā, json) 
 ```
3. Pārbaudīt konfigurāciju:
* Pēc konfigurēšanas DevOps speciālistam jāpārbauda, vai konfigurācija ir veiksmīga, izpildot:
```aws sts get-caller-identity  ```
* Ja konfigurācija ir pareiza, komandai jāatgriež lietotāja identifikācijas informācija.
4. Papildu drošības pasākumi:
* Jāizveido specifiski AWS IAM lietotāja atļaujas un piekļuves politikas, lai nodrošinātu ierobežotu piekļuvi atbilstošajiem AWS resursiem.

** Situācija 3: ** DevOps speciālists strādā pie jaunas infrastruktūras izveides AWS, un viņam ir 
nepieciešams izveidot jaunu SSH atslēgu pāru, lai varētu droši piekļūt jaunizveidotām EC2 
instancēm.
** Jautājums: ** Kādi soļi būtu jāseko DevOps speciālistam, lai izveidotu jaunu SSH atslēgu pāru, kas 
nodrošinātu drošu pieslēgumu nesen izveidotajām EC2 instancēm AWS vidē?

**Risinājums:**
DevOps speciālistam jāveic šādi soļi, lai izveidotu jaunu SSH atslēgu pāri:
1. Izveidot SSH atslēgu pāri:
* Komandā jāizpilda:
 ```ssh-keygen -t rsa -b 2048 -f my-key ```
* Tas izveidos privāto un publisko atslēgu (my-key un my-key.pub).
2. Augšupielādēt publisko atslēgu AWS:
* DevOps speciālistam jāaugšupielādē publiskā atslēga EC2 Instance Key Pairs sadaļā AWS Management Console vai jāizmanto komanda:

 ```aws ec2 import-key-pair --key-name "my-key" --public-key-material file://my-key.pub ```
3. Izveidot EC2 instanci ar jaunā atslēgas pāra izmantošanu:

* Izveidojot EC2 instanci, jānorāda jaunais atslēgas pāris:
 ``` aws ec2 run-instances --image-id ami-xxxxxxxx --count 1 --instance-type t2.micro --key-name my-key  ```
4. Pārliecināties, ka SSH piekļuve darbojas:

* Izmantojot SSH, DevOps speciālists var piekļūt jaunizveidotajai instancēm ar šo atslēgu:
 ``` ssh -i my-key ec2-user@<instance-public-ip> ```

**Situācija 4: ** DevOps speciālists vēlas pārbaudīt informāciju par noteiktu SSH atslēgu pāru, lai 
pārliecinātos, vai tā ir pareizi izveidota un konfigurēta.
** Jautājums: ** Kādi soļi jāveic, lai DevOps speciālists varētu pārliecināties, vai izvēlētais SSH atslēgu 
pāris ir pareizi izveidots un konfigurēts, nodrošinot drošu pieslēgumu sistēmai?

**Risinājums:**
DevOps speciālistam jāveic šādi soļi, lai pārliecinātos, ka SSH atslēgu pāris ir pareizi izveidots un konfigurēts:

1. Pārbaudīt atslēgas pāra esamību:

* Jānodrošina, ka privātā atslēga un publiskā atslēga atbilst viens otram un ir pieejami attiecīgajos direktorijos.
2. Pārbaudīt atslēgas pareizu augšupielādi:
* AWS Management Console vai izmantojot komandu aws ec2 describe-key-pairs, DevOps speciālists var pārbaudīt, vai atslēgas pāris ir augšupielādēts un pieejams AWS vidē.
3. Testēt SSH pieslēgumu:
* DevOps speciālists var izmēģināt pieslēgties EC2 instancei, izmantojot attiecīgo atslēgu:
 ```ssh -i /path/to/private-key.pem ec2-user@<instance-public-ip> ```
* Ja pieslēgums tiek veiksmīgi izveidots, atslēga ir konfigurēta pareizi.
**Situācija 5: ** DevOps speciālists strādā pie esošās EC2 infrastruktūras pārvaldības un vēlas iegūt 
informāciju par visām EC2 instancēm, kuras izmanto "t2.small" tipa instanču veidu.
**Jautājums:** Kā DevOps speciālists var iegūt precīzu informāciju par visām "t2.small" tipa EC2 
instancēm, kas izmantotas esošajā infrastruktūrā, un kā šī informācija var palīdzēt viņam efektīvi 
pārvaldīt resursus?
**Risinājums:** DevOps speciālistam jāveic šādi soļi, lai iegūtu informāciju par visām "t2.small" tipa EC2 instancēm:

1. Izmantojot AWS CLI:
* Lai iegūtu sarakstu ar visām instancēm, kas izmanto "t2.small" tipa, DevOps speciālists var izmantot šādu komandu:
```aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,InstanceType]" --filters "Name=instance-type,Values=t2.small"  ```
* Šī komanda atgriezīs sarakstu ar visām EC2 instancēm, kas izmanto šo instanču tipu.
2. Pārvaldīt instanču izmantošanu un izmaksas:
* Analizējot šos datus, DevOps speciālists var veikt optimizāciju, lai samazinātu izmaksas, pievienotu resursus vai veiktu mērogošanu, ja nepieciešams.
3. Pārbaudīt resursu izmantošanu:
* Pārbaudot instanču resursu patēriņu (piemēram, CPU, atmiņa), DevOps speciālists var secināt, vai "t2.small" instances tiek izmantotas optimāli vai nepieciešama to nomaiņa.

**Situācija 6:** DevOps speciālists vēlas iegūt informāciju par visām EC2 instancēm, kuras izmanto
"t2.small" un "t2.medium" tipa instanču veidu.
**Jautājums:**
Kādas metodes varētu izmantot DevOps speciālists, lai iegūtu informāciju par visām
"t2.small" un "t2.medium" tipa EC2 instancēm, un kā šī informācija var kalpot viņam par labu
pārvaldot infrastruktūru un resursus?

**Risinājums:** Izmantot AWS CLI lai filtrētu pēc instance type.
```
aws ec2 describe-instances --filters "Name=instance-type,Values=t2.small,t2.medium" --query "Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name,Tags]" --output table
```

### Situācija 7: 
DevOps speciālists vēlas saņemt informāciju par visām "t2.small" tipa EC2 instancēm un
to atribūtiem.
**Jautājums:** Kāda būtu efektīva pieeja, lai DevOps speciālists varētu iegūt pilnīgu informāciju par
visām "t2.small" tipa EC2 instancēm un izpētīt to atribūtus, lai veiktu precīzas analīzes?

**Risinājums:** Izmantot describe-instances ar filtru instance-type=t2.small.
```
aws ec2 describe-instances --filters "Name=instance-type,Values=t2.small" --output json
```

### Situācija 8: DevOps speciālists vēlas iegūt vispārīgu informāciju par visām eksistējošajām EC2
instancēm jūsu AWS infrastruktūrā.
**Jautājums:** Kā varētu efektīvi iegūt vispārīgu informāciju par visām eksistējošajām EC2 instancēm
jūsu AWS infrastruktūrā un kā šī informācija var noderēt viņam darbā ar infrastruktūru?

**Risinājums:** Izmantot describe-instances bez filtriem.
```
aws ec2 describe-instances --query "Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name]" --output table
```

### Situācija 9: DevOps speciālists vēlas iegūt visus EC2 instanču nosaukumus (ja tie ir norādīti tagos)
no eksistējošām instancēm AWS infrastruktūrā.
**Jautājums:** Kāds būtu optimāls veids, kā DevOps speciālists varētu iegūt visus EC2 instanču
nosaukumus (ja tie ir pievienoti tagiem) no esošajām instancēm jūsu AWS infrastruktūrā un kā šie
nosaukumi varētu noderēt viņa darbā?


**Risinājums:** Filtrēt un atlasīt instances ar atbilstošajiem tagiem (tag:Name).
```
aws ec2 describe-instances --query "Reservations[*].Instances[*].Tags[?Key=='Name'].Value" --output text
```

### Situācija 10: DevOps speciālists vēlas iegūt informāciju par visām "t2.small" tipa EC2 instancēm,
tostarp nosaukumu (ja tas ir norādīts tagos) un instancijas tipu.
**Jautājums:** Kā viņš varētu precīzi iegūt informāciju par visām "t2.small" tipa EC2 instancēm, tostarp
nosaukumu (ja tas ir norādīts tagos), kā arī pašu instancijas tipu, un kā šie dati varētu palīdzēt viņam
veiksmīgi pārvaldīt un optimizēt infrastruktūru?

**Risinājums:** Kombinēt filtrus un atlasīt konkrētus atribūtus.
```
aws ec2 describe-instances --filters "Name=instance-type,Values=t2.small" --query "Reservations[*].Instances[*].[InstanceId, InstanceType, Tags[?Key=='Name'].Value]" --output table
```

### Situācija 11: DevOps speciālists vēlas apturēt noteiktas EC2 instancēs, lai ietaupītu resursus vai veiktu kādu apkopi.
### Jautājums: Kā viņš varētu efektīvi apturēt izvēlētās EC2 instancēs, lai sasniegtu resursu taupīšanas vai apkopes mērķus, un kādi būtu labākie veidi, kā to darīt, saglabājot datu un lietotnes nepieciešamību?



Lai efektīvi apturētu izvēlētās EC2 instances, DevOps speciālists var sekot šiem soļiem, kas ļaus ietaupīt resursus vai veikt apkopi, vienlaikus nodrošinot datu un lietotņu nepieciešamību:

1. **Instances identificēšana**:
   - Izvēlies EC2 instances, kuras vēlies apturēt. Tas var ietvert vienu vai vairākas instances.

2. **Pirms apturēšanas sagatavošana**:
   - Pārliecinies, ka visiem svarīgiem datiem ir dublējumi. Izmanto EBS snapshotus vai S3, lai saglabātu datus.
   - Pārbaudi, vai instancei piešķirtie resursi, piemēram, EBS apjomi, ir saglabāti un pieejami pēc apturēšanas.

3. **Instance apturēšana**:
   - Izmanto AWS Management Console, lai apturētu instances:
     - Dodieties uz EC2 dashboard.
     - Atzīmē instances, kuras vēlies apturēt.
     - Izvēlies **Actions** un pēc tam **Instance State** > **Stop**.
   - Alternatīvi, izmanto AWS CLI:
     ```
     aws ec2 stop-instances --instance-ids i-1234567890abcdef0
     ```
   - Pārliecinies, ka instancēm ir piešķirts piemērots status (Stopped).

4. **Automatizācija (ja nepieciešams)**:
   - Izmanto AWS Lambda funkcijas un CloudWatch Events, lai automatizētu instances apturēšanu un startēšanu noteiktos laikos vai noteiktos apstākļos.

5. **Pārbaude un monitorings**:
   - Pārliecinies, ka instances ir apturētas veiksmīgi un monitorē to statusu, izmantojot AWS CloudWatch vai citus pārraudzības rīkus.

6. **Instance atjaunošana** (pēc apkopes):
   - Kad nepieciešams, atjauno instances, izmantojot AWS Management Console vai AWS CLI:
     ```
     aws ec2 start-instances --instance-ids i-1234567890abcdef0
     ```
   - Pārbaudi, vai instance ir veiksmīgi atjaunota un visi pakalpojumi darbojas kā paredzēts.

Veicot šos soļus, DevOps speciālists varēs efektīvi apturēt izvēlētās EC2 instances, nodrošinot resursu taupīšanu vai veicot nepieciešamo apkopi, nezaudējot svarīgus datus vai lietotņu darbspēju. 


### Situācija 12: DevOps speciālists ir nolēmis atsākt darbību uz noteiktām apturētām EC2 instancēm, lai atjaunotu pakalpojumu pieejamību.
### Jautājums: Kā viņš varētu efektīvi atsākt darbību uz iepriekš apturētajām EC2 instancēm, lai nodrošinātu pakalpojuma pieejamību un minimizētu iespējamos traucējumus lietotājiem?

Lai efektīvi atsāktu darbību uz iepriekš apturētajām EC2 instancēm un nodrošinātu pakalpojumu pieejamību, DevOps speciālists var sekot šiem soļiem:

1. **Instances identificēšana**:
   - Izvēlies apturētās EC2 instances, kuras vēlies atsākt.

2. **Instances stāvokļa pārbaude**:
   - Pārliecinies, ka instances ir apturētas un tām nav nekādu kļūdu vai problēmu.
   - Var izmantot AWS Management Console vai AWS CLI, lai pārbaudītu instance stāvokli:
     ```
     aws ec2 describe-instances --instance-ids i-1234567890abcdef0
     ```

3. **Instance atsākšana**:
   - Izmanto AWS Management Console, lai atsāktu instances:
     - Dodieties uz EC2 dashboard.
     - Atzīmē instances, kuras vēlies atsākt.
     - Izvēlies **Actions** un pēc tam **Instance State** > **Start**.
   - Alternatīvi, izmanto AWS CLI:
     ```
     aws ec2 start-instances --instance-ids i-1234567890abcdef0
     ```

4. **Datu un lietotņu pārbaude**:
   - Pēc instances atsākšanas pārliecinies, ka visas lietotnes un pakalpojumi darbojas pareizi.
   - Pārbaudi datu integritāti un pārliecinies, ka visi nepieciešamie resursi ir pieejami.

5. **Monitorings un pārraudzība**:
   - Izmanto AWS CloudWatch vai citus pārraudzības rīkus, lai monitorētu instance veiktspēju un ātri identificētu jebkādas problēmas vai anomālijas.
   - Pārliecinies, ka visi brīdinājumi un paziņojumi ir pareizi konfigurēti, lai ātri reaģētu uz iespējamām problēmām.

6. **Automatizācija (ja nepieciešams)**:
   - Izmanto AWS Lambda funkcijas un CloudWatch Events, lai automatizētu instances atsākšanu noteiktos laikos vai noteiktos apstākļos.

Šie soļi palīdzēs DevOps speciālistam efektīvi atsākt darbību uz iepriekš apturētajām EC2 instancēm, nodrošinot pakalpojuma pieejamību un minimizējot iespējamos traucējumus lietotājiem. Ja tev nepieciešama papildus informācija vai padoms, droši jautā!

### Situācija 13: DevOps speciālists ir nolēmis pilnībā izslēgt (terminēt) noteiktas EC2 instancijas, jo tās vairs netiek izmantotas un ir nepieciešams atbrīvot resursus.
### Jautājums: Kā viņš varētu veiksmīgi un droši izslēgt (terminēt) izvēlētās EC2 instancijas, lai nodrošinātu optimālu resursu izmantošanu un izvairītos no nevēlamām sekām uz infrastruktūru vai datiem?

Lai veiksmīgi un droši izslēgtu (terminētu) izvēlētās EC2 instances un nodrošinātu optimālu resursu izmantošanu, DevOps speciālists var sekot šiem soļiem:

1. **Datu dublēšana un saglabāšana**:
   - Pārliecinies, ka visi svarīgie dati ir dublēti un saglabāti drošā vietā. Izmanto EBS snapshotus vai S3, lai saglabātu nepieciešamos datus.

2. **Pakalpojuma pārcelšana (ja nepieciešams)**:
   - Ja instances darbojas kritiski svarīgi pakalpojumi, pārcel tos uz citām instancēm vai resursiem, lai nodrošinātu nepārtrauktu pakalpojumu pieejamību.

3. **Instance terminēšanas sagatavošana**:
   - Identificē instances, kuras jāterminē, izmantojot AWS Management Console vai AWS CLI:
     ```
     aws ec2 describe-instances --instance-ids i-1234567890abcdef0
     ```

4. **Instance terminēšana**:
   - Izmanto AWS Management Console, lai terminētu instances:
     - Dodieties uz EC2 dashboard.
     - Atzīmē instances, kuras vēlies terminēt.
     - Izvēlies **Actions** un pēc tam **Instance State** > **Terminate**.
   - Alternatīvi, izmanto AWS CLI:
     ```
     aws ec2 terminate-instances --instance-ids i-1234567890abcdef0
     ```

5. **Nepieciešamo resursu atbrīvošana**:
   - Pārbaudi, vai instance ir veiksmīgi terminēta un visi saistītie resursi, piemēram, EBS apjomi, ir atbrīvoti vai izdzēsti, ja tie vairs nav nepieciešami.

6. **Monitoring un pārraudzība**:
   - Pārliecinies, ka terminēšana ir veiksmīga, izmantojot AWS CloudWatch vai citus pārraudzības rīkus, lai monitorētu infrastruktūru un pārliecinātos, ka nav radušās nekādas problēmas vai traucējumi.

7. **Resursu izmantošanas optimizācija**:
   - Pārskati un analizē atlikušos resursus, lai pārliecinātos, ka tie tiek izmantoti optimāli. Veic nepieciešamos uzlabojumus, lai uzlabotu resursu efektivitāti.

Veicot šos soļus, DevOps speciālists varēs veiksmīgi un droši terminēt izvēlētās EC2 instances, nodrošinot optimālu resursu izmantošanu un izvairoties no nevēlamām sekām uz infrastruktūru vai datiem. 

### Situācija 14: DevOps speciālists vēlas izveidot jaunu drošības grupu (security group) AWS infrastruktūrā, lai kontrolētu ienākošos un izejošos tīkla pieslēgumus konkrētam VPC (Virtual Private Cloud).
### Jautājums: Kā viņš varētu veiksmīgi izveidot jaunu drošības grupu AWS infrastruktūrā, kas ļautu kontrolēt ienākošos un iziejošos tīkla pieslēgumus specifiskajam VPC, un kādas būtu galvenās darbības, lai nodrošinātu drošību un pareizu tīkla uzraudzību?

Lai veiksmīgi izveidotu jaunu drošības grupu (security group) AWS infrastruktūrā, kas ļautu kontrolēt ienākošos un izejošos tīkla pieslēgumus specifiskajam VPC, DevOps speciālists var sekot šiem soļiem:

1. **Drošības grupas izveide**:
   - Atver AWS Management Console.
   - Dodieties uz **EC2** sadaļu un izvēlieties **Security Groups** zem **Network & Security**.
   - Klikšķiniet uz **Create Security Group**.
   - Ievadiet drošības grupas nosaukumu un aprakstu.
   - Izvēlieties VPC, kurai šī drošības grupa tiks piešķirta.

2. **Inbound Rules konfigurēšana (ienākošie noteikumi)**:
   - Klikšķiniet uz **Add Rule** zem **Inbound Rules**.
   - Izvēlieties **Type** (piemēram, HTTP, HTTPS, SSH, Custom TCP utt.).
   - Norādiet **Port Range** (piemēram, 80, 443, 22 utt.).
   - Izvēlieties **Source** (piemēram, konkrēta IP adrese, CIDR bloks, vai drošības grupa).
   - Klikšķiniet uz **Add Rule**, lai pievienotu vēl citus noteikumus.

3. **Outbound Rules konfigurēšana (izejošie noteikumi)**:
   - Klikšķiniet uz **Add Rule** zem **Outbound Rules**.
   - Izvēlieties **Type**, norādiet **Port Range** un izvēlieties **Destination**.
   - Klikšķiniet uz **Add Rule**, lai pievienotu vēl citus noteikumus.

4. **Drošības grupas piešķiršana instancēm**:
   - Pēc drošības grupas izveides un konfigurēšanas, atzīmējiet EC2 instances, kurām šī drošības grupa jāpiemēro.
   - Atveriet instances konfigurācijas paneli un izvēlieties **Networking** cilni.
   - Klikšķiniet uz **Change Security Groups** un pievienojiet izveidoto drošības grupu.

5. **Drošības pārbaude un uzraudzība**:
   - Regulāri pārskatiet un atjauniniet drošības grupas noteikumus, lai tie atbilstu jaunajām drošības prasībām un tīkla struktūrai.
   - Izmantojiet AWS CloudWatch un citus pārraudzības rīkus, lai uzraudzītu tīkla trafiku un identificētu iespējamās drošības problēmas.

6. **Automatizācija un pārvaldība**:
   - Izmantojiet infrastruktūras kā koda (IaC) rīkus, piemēram, AWS CloudFormation vai Terraform, lai automatizētu drošības grupu izveidi un pārvaldību.
   - Izstrādājiet un īstenojiet drošības politikas, lai nodrošinātu atbilstību un konsekvenci visā organizācijā.

Šie soļi palīdzēs DevOps speciālistam veiksmīgi izveidot jaunu drošības grupu AWS infrastruktūrā, nodrošinot tīkla pieslēgumu kontroli, drošību un pareizu tīkla uzraudzību. Ja nepieciešama papildus informācija vai padoms, droši jautā!

### Situācija 15: DevOps speciālists vēlas iegūt informāciju par visām AMI (Amazon Machine Image) attēliem, kuras pieder viņa kontam (self) un Amazon sniedzējam.
### Jautājums: Kā viņš varētu veiksmīgi iegūt informāciju par visiem AMI attēliem, kas saistīti ar viņa kontu un ir pieejami no AWS, un kā šī informācija varētu kalpot viņam pieņemot lēmumus par attēlu izmantošanu un konfigurāciju?


Lai veiksmīgi iegūtu informāciju par visiem AMI attēliem, kas saistīti ar viņa kontu un ir pieejami no AWS, DevOps speciālists var izmantot AWS Management Console vai AWS CLI. Šeit ir soļi, kā to izdarīt:

1. **Izmantojot AWS Management Console**:
   - Pieslēdzieties AWS Management Console.
   - Dodieties uz **EC2** sadaļu un izvēlieties **AMIs** zem **Images**.
   - Pārlūkojiet sarakstu ar visiem AMI attēliem, kas ir pieejami jūsu kontā un no AWS.
   - Varat izmantot filtrēšanas opcijas, lai meklētu specifiskus attēlus vai attēlus, kas pieder konkrētam kontam.

2. **Izmantojot AWS CLI**:
   - Lai iegūtu informāciju par visām AMI attēliem, kuras pieder jūsu kontam, izmantojiet komandu:
     ```
     aws ec2 describe-images --owners self
     ```
   - Lai iegūtu informāciju par visām publiskajām AMI attēliem, kas ir pieejami no AWS, izmantojiet komandu:
     ```
     aws ec2 describe-images --owners amazon
     ```
   - Ja vēlaties iegūt specifiskāku informāciju, piemēram, AMI ID, nosaukumu, izveides datumu utt., varat izmantot papildu filtrus:
     ```
     aws ec2 describe-images --owners self --query 'Images[*].{ID:ImageId,Name:Name,CreationDate:CreationDate}'
     ```

Šī informācija var kalpot DevOps speciālistam, pieņemot lēmumus par attēlu izmantošanu un konfigurāciju, piemēram:

- **Attēlu versiju pārvaldība**: Izmantojot jaunākās AMI versijas, lai nodrošinātu, ka ir izmantotas visas jaunākās funkcijas un drošības atjauninājumi.
- **Attēlu optimizācija**: Izvēloties AMI attēlus, kas ir optimizēti konkrētām lietotnēm vai darba slodzēm, lai uzlabotu veiktspēju un resursu izmantošanu.
- **Attēlu pieejamība**: Pārbaudot, vai nepieciešamie AMI attēli ir pieejami reģionā, kurā ir izvietoti jūsu resursi.
- **Drošības apsvērumi**: Pārliecinoties, ka izmantotie AMI attēli atbilst drošības prasībām un politikām.

Veicot šos soļus, DevOps speciālists varēs iegūt visaptverošu informāciju par visiem AMI attēliem, kas saistīti ar viņa kontu un ir pieejami no AWS, un pieņemt informētus lēmumus par attēlu izmantošanu un konfigurāciju. 


### Situācija 16: DevOps speciālists vēlas iegūt informāciju par statusu visām norādītajām EC2 instancēm, lai pārbaudītu, vai tās darbojas un kāds ir to statuss.
### Jautājums: Kā viņš varētu efektīvi iegūt informāciju par norādītajām EC2 instancēm, lai noskaidrotu to darbību un pašreizējo statusu, un kā šī informācija varētu viņam palīdzēt nodrošināt optimālu infrastruktūras veiktspēju un darbību?



Lai efektīvi iegūtu informāciju par norādīto EC2 instanču statusu un darbību, DevOps speciālists var izmantot šādas darbības:

1. **Izmantojot AWS Management Console**:
   - Pieslēdzieties AWS Management Console.
   - Dodieties uz **EC2** sadaļu.
   - Izvēlieties **Instances**.
   - Filtrējiet instances, ievadot konkrētos instance ID vai citus atslēgvārdus.
   - Pārbaudiet statusu kolonnā **Instance State** (Running, Stopped utt.).

2. **Izmantojot AWS CLI**:
   - Lai iegūtu informāciju par norādītajām instancēm, izmantojiet komandu:
     ```
     aws ec2 describe-instances --instance-ids i-1234567890abcdef0 i-0987654321abcdef0
     ```
   - Jūs varat arī izmantot filtrus, lai iegūtu specifisku informāciju par instanču statusu:
     ```
     aws ec2 describe-instances --instance-ids i-1234567890abcdef0 i-0987654321abcdef0 --query 'Reservations[*].Instances[*].{ID:InstanceId,State:State.Name,Type:InstanceType,LaunchTime:LaunchTime}'
     ```

3. **Informācijas interpretācija**:
   - Pārbaudiet rezultātus, lai noskaidrotu instanču statusu (Running, Stopped, Terminated utt.).
   - Pārskatiet papildu informāciju, piemēram, instance tipa, palaišanas laiku, resursus utt., lai labāk saprastu katras instances darbību un stāvokli.

4. **Monitoring un pārraudzība**:
   - Izmantojiet AWS CloudWatch, lai monitorētu instanču veiktspēju un ātri identificētu problēmas.
   - Konfigurējiet brīdinājumus un paziņojumus, lai ātri reaģētu uz iespējamām problēmām vai anomālijām.

5. **Optimizācijas pasākumi**:
   - Pārskatiet rezultātus un pieņemiet lēmumus par instanču resursu optimizāciju, piemēram, instances tipu maiņu, ja nepieciešams vairāk vai mazāk resursu.
   - Pārbaudiet, vai ir kādas neaktīvas vai reti izmantotas instances, kuras varētu apturēt vai terminēt, lai ietaupītu resursus.

Veicot šos soļus, DevOps speciālists varēs efektīvi iegūt informāciju par norādīto EC2 instanču darbību un statusu, un izmantot šo informāciju, lai nodrošinātu optimālu infrastruktūras veiktspēju un darbību. 
