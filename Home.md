# Asennushakemistot ja perusasetukset

Seuraavasta koodikatkelmassa on keskeiset oletusasetukset

## Tietokannan pääkäyttäjä

Tietokannan pääkäyttäjälle luotiin tili 'postgres'.
Lisää pääkäyttäjiä voi luoda **psql**-komennolla. Komennon suoritus edellyttää impersonointia 'postgres'-käyttäjäksi: "sudo -i -u postgres'. Tämän jälkeen käynnistetään komentopohjainen sql-tulkki komennolla "pswl" Uusi käyttäjätunnus on luotava versio 15 tukemalla tavalla: CREATE ROLE **** PASSWORD '******' SUPERUSE INHERIT LOGIN;' Käyttäjäluonnin onnistumisen voi tarkistaa komennolla '\du'.

## Palomuuriasetukset
Graafinen palomuurin hallintaohjelma ei välttämättä tee  liikenteen sallivaa sääntöä oikein. Säännön voi tehdä terminaalissa komennolla: 'SUDO ufw allow from 192.168.192.0/24 port 5432 proto tcp". Terminaalissa tehtyjä sääntöjä ei voi muokata graafisesta käyttöliittymästä.

## postgresql.conf
```
listen_addresses = '*'		# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
superuser_reserved_connections = 3	# (change requires restart)

## pg_hba.conf
Allow connections from local area network(intranet VMnet 2)
host    all             all             192.168.192.0/24        scram-sha-256
```