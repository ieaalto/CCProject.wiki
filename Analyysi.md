# Analyysi Wigginsin mallin avulla

Ohjelman tarkoitus on löytää yksiäänisiä melodioita jotka kuvastavat jotakin käyrää ja ovat jollain tavalla musikaalisia. Voidaan siis sanoa että Wigginsin mallin säännöstöä R vastaa kaikkien yksiäänisten melodioiden joukko ja evaluaatio E on sellaisten melodioiden joukko, joiden jollain tavalla voidaan sanoa kuvastavan määrättyä dataa ja jotka ovat musikaalisia. 

Ohjelman hakumenetelmä asettaa joitakin rajoja hakuavaruudelle T. Markov-ketju ja nuottien pituuksiin liittyvät rajoitukset rajaavat ulos mahdollisten melodioiden kirjon melko pieneen R:n osajoukkoon. Myös ohjelman fitnessfunktiolla on melko suppeat kriteerit E:hen kuuluvien kappaleiden löytämiseksi. Niinpä ohjelman tuotokset alkavat nopeasti toistaa itseään. 

Mihinkää transformationaaliseen luovuuteen ohjelma ei ole kykenevä. Wigginsinkin mukaan tämä vaatisi tietoutta R:stä sekä T:stä. Ne ovat kuitenkin ohjelman ulottumattomissa. 

Yleisesti ottaen ohjelman luovuus on hyvin tiukasti määriteltyä ja ennalta arvattavaa sorttia. Niinpä varsinkin tuotosten uutuusarvo kärsii. 