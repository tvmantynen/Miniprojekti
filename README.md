# Miniprojekti

## Johdanto

Projektin tavoite on automatisoida Debian-palvelimen käyttöönotto Ansiblella. Kokonaisuuteen kuuluu käyttäjähallinta, pakettien asennus, SSH-asetukset ja palomuuri.

## Käytetty ympäristö

  - Käyttöjärjestelmä: Debian (virtuaalikone)
  - Työkalut: Ansible, Git, nano
  - Versionhallinta: GitHub-repositorio Miniprojekti
  - Playbook ajetaan paikallisesti (hosts: localhost)

## Suunnittelu ja työnjako

  - Henkilö A: käyttäjähallinta, ryhmät, sudo-oikeudet ja pakettien asennus
  - Henkilö B: SSH-konfiguraatio, palomuuri ja palveluiden hallinta
  - Yhdessä: suunnittelu, GitHub, yhdistäminen, testaus ja viimeistely.
    

## Toteutus

### Käyttäjähallinta sekä pakettien asennus
2026-11-30 start 16:25 / MacBook Pro (Apple M3 Pro) / macOS Tahoe version 26.6.1

Käyttäjähallintaa varten loin oman users-roolin, määrittelin sen asetuksen sekä toteutin ohjelmistopakettien asennuksen automatisoinnin ja loin sitä varten packages-roolin.

```Bash
touch roles/users/tasks/main.yml
touch roles/packages/tasks/main.yml
```

<img width="1068" height="210" alt="2026-11-30 at 16 27 24" src="https://github.com/user-attachments/assets/0360c7e2-d0d6-49bd-995d-faac42763fa1" />

Roolissa luotiin uusi käyttäjäryhmä nimeltä projectgroup sekä käyttäjä projectuser. Käyttäjä lisättiin luotuun käyttäjäryhmään ja järjestelmän sudo-ryhmään. Lisäksi käyttäjän kotihakemiston luominen määriteltiin automaattiseksi parametrillä create_home:true.

Toteutuksessa käytettiin Ansible-moduuleja ansible.builtin.group ja ansible.builtin.user. Parametrillä append: true varmistettiin, että uudet ryhmäjäsenyydet lisätään poistamatta muita ryhmäjäsenyyksi.

<img width="1210" height="322" alt="2026-11-30 at 22 54 36" src="https://github.com/user-attachments/assets/0e0be682-7581-4fd9-969b-bc21bfd37d4a" />

Playbookin syntaksi tarkistettu ja ja ajettu onnistuneesti. Ansible toteutti käyttäjähallinana sekä ohjelmistopakettien asennuksen määritellyllö tavalla.

```Bash
ansible-playbook -i hosts.ini site.yml --syntax-check
aisle-playbook -I hosts.ini site.yml -K
```

<img width="1206" height="323" alt="2026-11-30 at 23 17 42" src="https://github.com/user-attachments/assets/bfadfc19-c199-4108-90ff-810a4914b250" />


Lopuksi tallensin ja lähetin tekemäni muutokset yhteiseen GitHub-repositorioon seuraavilla Git-komennoilla:

```bash
git add .
git commit -m "Add user and package roles"
git push
```


 <img width="1123" height="442" alt="2026-11-30 at 16 33 32" src="https://github.com/user-attachments/assets/0f65d39f-7937-4aa3-8799-116e1c00bd76" />

### Käyttäjähallinta sekä pakettien asennus
2026-12-02 start 09:18 / MacBook Pro (Apple M3 Pro) / macOS Tahoe version 26.6.1

Packages-roolissa automatisoitiin kolmen ohjelmistopaketin asennus Debian-palvelimelle. Asennettavat paketit olivat tree, curl ja htop.

Toteutuksessa käytettiin ansible.builtin.apt-moduulia. Parametrilla state: present määriteltiin, että paketit halutaan pitää asennettuina. Lisäksi update_cache: true määritti pakettiluettelon päivityksen ennen asennusta.

<img width="1180" height="422" alt="2026-12-02 at 9 28 44" src="https://github.com/user-attachments/assets/7d763145-4148-4561-a340-b4fd80869710" />

## SSH-rooli

Aloitettu roolien kansiorakenteen luomisella

    mkdir -p roles/ssh/tasks roles/ssh/handlers roles/firewall/tasks roles/services/tasks

jonka jälkeen open ssh palvelimen asennus. Se kieltää root kirjautumisen ja tyhjät salasanat. Asetukset muutetaan lineinfile-moduulilla. Validate-rivi tarkistaa asetustiedoston ennen tallennusta. Näin virheellinen asetus ei riko SSH:ta.

<img width="658" height="427" alt="SSH_rooli" src="https://github.com/user-attachments/assets/75c407f5-7534-4171-afc9-db9d772b6f4d" />

Seuraavaksi luotiin handler joka käynnistää SSH:n uudelleen vain, jos asetuksia muutetaan. 

<img width="628" height="223" alt="handlerit_ssh" src="https://github.com/user-attachments/assets/f1db5e0a-4449-4dac-902d-1f2ff615391d" />

## Palomuurirooli

Rooli asentaa ufw:n. Ensin sallitaan SSH (portti 22), jotta yhteys ei katkea. Sen jälkeen sisääntuleva liikenne estetään oletuksena ja palomuuri otetaan käyttöön

<img width="732" height="506" alt="Palomuuri_rooli" src="https://github.com/user-attachments/assets/670a1a30-7521-4155-b91f-e939e3fd5291" />

## Palveluiden hallinta 

Rooli varmistaa, että ssh ja ufw ovat käynnissä. Ne myös käynnistyvät automaattisesti koneen käynnistyessä.

<img width="640" height="322" alt="Palveluiden_hallinta" src="https://github.com/user-attachments/assets/b47ee9e9-754f-49c8-866f-da2bceafb51c" />

## Idempotenssi 

`2026-12-02 klo 09:42`

Ensimmäisen testin jälkeen todettiin playbookin toimivan. Tämän jälkeen playbook ajettin myös toistamiseen idempotentin testaamiseksi. Toisella ajokerralla Ansible ei tehnyt tarpeettomia muutoksia, vaan tuloksena oli changed=0. Tämä osoitti automaation toimivan idempotentisti eli järjestelmän ollessa jo määritellyssä tilassa Ansible ei muuta sistä uudelleen tarpeettomasti.

```Bash
ansible-playbook -I hosts.ini site.yml -K
```

<img width="1213" height="355" alt="2026-12-02 at 9 42 58" src="https://github.com/user-attachments/assets/772fac75-157b-420a-a7cf-4c7fc8254f3c" />


<img width="1223" height="73" alt="2026-12-02 at 9 47 03" src="https://github.com/user-attachments/assets/e93400f8-3aa2-4485-bd3a-cf1322a9e7b7" />


## Lähteet

https://nhimg.org/glossary/permitrootlogin/

https://terokarvinen.com/hello-ansible/

https://ostechnix.com/set-up-configure-secure-ssh-debian-linux/

Claude.ai: komentoihin apuja ja selityksiä








