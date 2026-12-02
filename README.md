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

## Yhteinen playbook 

Roolit lisättiin site.yml-tiedostoon 





