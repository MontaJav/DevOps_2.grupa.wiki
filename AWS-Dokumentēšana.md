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