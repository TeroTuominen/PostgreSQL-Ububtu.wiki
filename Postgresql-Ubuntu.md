# Asennushakemistot ja perusasetukset

Palvelimena käytetään versioita 14 **apt** repositoriosta ```apt-get install postgresql-15```

Seuraavasta koodikatkelmassa on keskeiset oletusasetukset

## Tietokannan pääkäyttäjä

Tietokannan pääkäyttäjälle luotiin tili 'postgres'.
Lisää pääkäyttäjiä voi luoda **psql**-komennolla. Komennon suoritus edellyttää impersonointia 'postgres'-käyttäjäksi: "sudo -i -u postgres'. Tämän jälkeen käynnistetään komentopohjainen sql-tulkki komennolla "pswl" Uusi käyttäjätunnus on luotava versio 15 tukemalla tavalla: CREATE ROLE **** PASSWORD '******' SUPERUSE INHERIT LOGIN;' Käyttäjäluonnin onnistumisen voi tarkistaa komennolla '\du'.

## Palomuuriasetukset
Graafinen palomuurin hallintaohjelma ei välttämättä tee  liikenteen sallivaa sääntöä oikein. Säännön voi tehdä terminaalissa komennolla: 'SUDO ufw allow from 192.168.192.0/24 to any port 5432 proto tcp". Terminaalissa tehtyjä sääntöjä ei voi muokata graafisesta käyttöliittymästä.

Järjestelmähallinta

Palveluiden ja käyttäjien hallintaa varten koneeseen on asennettu **Webmin**-hallintasovellus. Asennus on tehty seuraavan ohjeen mukaisesti:
https://www.digitalocean.com/community/tutorials/how-to-install-webmin-on-ubuntu-20-04 Sovellus kuuntelee TCP-porttia '10000'.

## postgresql.conf

Asennuksen jälkeen aktivoidaan kaikki verkkokortit ottamaan vastaan yhteyksiä. Se tehdään muokkaamalla 'postgresql.conf'-tiedostoa sopivalla editorilla esim. **nano**. Muokkaus on tehtävä pääkäyttäjänä. Asetustiedosto löytyvät hakemistosta '/etc/postgresql/15/main'.

```
listen_addresses = '*'		# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
superuser_reserved_connections = 3	# (change requires restart)

## pg_hba.conf

Tiedostoon lisätään kaikille käyttäjille pääsy kaikkiin tietokantoihin paikallisesta lähiverkosta '192.162.192.0/24'

Allow connections from local area network(intranet VMnet 2)
host    all             all             192.168.192.0/24        scram-sha-256
```