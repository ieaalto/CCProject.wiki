# Asennus

Kloonaa Git-repo osoitteesta https://github.com/ieaalto/CCProject.git. Suorita main.py komentoriviltä. Lopullinen ohjelma käyttää vain peruskirjastoja. Mukana projektissa on myös semanttista analyysiä varten toteutettu toiminnallisuus, joka käyttää gensimiä ja NLTK:ta, mutta lopullinen ohjelma ei käytä sitä.

Koska Google Trends lyö hanat kiinni melko äkkiä jos pyyntöjä tulee liikaa, mockidataa voi käyttää parametrilla --mock. 

Suorituskyky on huono, joten melodioiden generoiminen vaati vähän kärsivällisyyttä. Pari minuuttia saattaa ottaa. Generointia voi toki nopeuttaa vähentämällä sukupolvien määrää ja kokoa settings.py:ssä config-kansiossa.