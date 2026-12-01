# Miniprojekti
Palvelintenhallinnan 2026 syksyn miniprojekti, nimimerkki Nginx Web Server Automation

**Projektissa** automatisoitiin Debian-palvelimen käyttöönotto Ansiblella. Automaatiossa asentuu ja konfiguroituu Nginx ja se julkaisee oman HTML-verkkosivun. 

**Projektin tarkoituksena** on vähentää manuaalista työtä, poistaa konffausvirheet ja mahdollistaa käyttöönotto nopeasti ja yhdenmukaisesti. 

Projektin lopputulos: 
<img src="Miniprojekti/screenshot.jpg" alt="Nginx-verkkopalvelimen lopputulos" width="800">

**Tekijät**
- Joel
- Sebastiana
**Lisenssi**
  Tämä projekti on lisensoitu GNU GPL v3 -lisenssillä. Katso [LICENSE](LICENSE).
**Lataaminen**
  Kloonaa projekti GitHubista:
  
  `git clone https://github.com/JoelJokinen/Miniprojekti.git`
  `cd Miniprojekti`

**Käyttöönotto**
Debian 13 koneelle täytyy ladata Sudo, Curl ja Ansible ennen kuin voidaan ajaa projekti. 
Voidaan käyttää komentoja:
`su -`, sitten `apt install sudo`  
`sudo apt install curl`   
`sudo apt install ansible`  

Playbook ajetaan komennolla `ansible-playbook -i inventory.ini nginx.yml -K` hakemistosta nginxpro, joka sijaitsee Miniprojekti kansiossa, joka ladataan githubista komennolla `git clone https://github.com/JoelJokinen/Miniprojekti.git`

Voidaan varmistaa ja nähdä lopputulos ajamalla erilaisia testejä, esimerkiksi: 
- Ajetaan playbook useaan otteeseen ja jos mikään ei muutu, on tila idempotentti
- `curl localhost` näyttää toimivan verkkosivun
- `systemctl status nginx` näyttää nginxin olemassaolon ja toimintatilan statuksen
-  `systemctl status ufw`  `sudo ufw status verbose` näyttää palomuurin olemassaolon ja toimintatilan statuksen











**Käytetyt teknologiat:** 
- Debian 13
- Ansible
- Nginx
- SSH
- HTML

  Tietoturva:
  Käytetty UFW-palomuuria ja muutettu Nginxin tietoturva-asetuksia. 
