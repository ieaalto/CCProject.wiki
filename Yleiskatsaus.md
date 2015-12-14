# Yleiskatsaus

Lyhyesti ohjelma hakee annetun hakusanan esiintyvyyden Google Trendsistä ja datan perusteella musiikkia. Alkuperäiseen aihemäärittelyyn kuului myös semanttisen analyysin avulla hakusanalle määriteltävä tunnelma tai tunnetila, jonka tulisi kuulua tuotoksessa. Päätin kuitenkin jättää tämän pois ja keskittyä olennaiseen, eli datan saamiseen esiin musiikissa mielekkäällä tavalla. Lopullisen ohjelman tuotosten pitäisi siis kuullostaa rauhalliselta sanan esiintyvyyden ollessa matala, ja aktiiviselta sen ollessa korkea. 

Pääasiallinen menetelmä musiikin generointiin on geneettinen algoritmi, jonka fitnessfunktio perustuu datan kasvunopeuden vertaaminen genotyypistä mitattavien piirteiden kasvunopeuteen. Data pilkotaan nouseviksi ja laskeviksi jaksoiksi. Dataa verrataan genotyypin ajallisesti vastaaviin jaksoihin. Piirteen tulisi muuttua dataa vastaavasti näillä jaksoilla. Tätä mitataan laskemalla piirteen arvon poikkeama ideaalista jokaista nuottia kohden. Fitnessfunktion kokonaisarvo on kaikkien jaksojen keskipoikkeaman harmoninen keskiarvo. Päädyin käyttämään harmonista keskiarvoa, sillä aritmeettinen keskiarvo suosi tasapaksuja genotyyppejä; tuotokset olivat usein hyvin toisteisia eivätkä ne todellisuudessa vastanneet dataa lainkaan.

Risteytysfunktio leikkaa genotyypit satunnaisesta kohtaa ja liimaa ne yhteen. Näin genotyyppien pituus vaihtelee. Pituus on kuitenkin rajoitettu, sillä kohtuuttoman pitkät genotyypit saattavat haitata suorituskykyä. Ennen pituuden rajoittamista ohjelma palautti pahimmillaan kaksi ja puoli tuntia pitkän kappaleen. Fitnessfunktio ei mittaa mitenkään genotyypin musikaalisuutta yleisessä mielessä. Jotta tuotokset olisivat miellyttävämpiä otin käyttöön Markov-ketjun satunnaisten sävelten tuottamiseen. Nuottien kestot ovat satunnaisia mutta valitaan tyypillisistä vaihtoehdoista. 




   