Erillistä kokeen palautustilaisuutta ei järjestetä. Oman kokeen arvostelusta voi kysyä suoraan kunkin tehtävän korjaajalta joko emailitse tai irkissä:

* tehtävät 1, 2 ja 5 mluukkai, mluukkai@cs.helsinki.fi
* tehtävät 3 ja 4 Coolness, chra@cs.helsinki.fi

## tehtävä 1

Sovelluksen toiminta osoitteeseen http://localhost:3000/departments/1 HTTP GET -pyynön yhteydessä: 

1. routes.rb:n määrittelyn <code>get '/departments/:id', to:'departments#show'</code> takia pyynnön hoitaa <code>DepartmentsController</code>-luokan metodi <code>show</code>. 
2. routes.rb:n määrittelyn ansiosta urlin resurssin yksilöivä osa asetetaan <code>params</code>-hashin avaimen <code>:id</code> arvoksi
3. kontrolleri hakee tietokannasta tunnistetta vastaavan resurssin
4. tietokantahaku tapahtuu resurssia vastaavan model-luokan <code>Department</code> luokkametodin <code>find</code> avulla
5. haettua resurssia käsitellään <code>Department</code>-luokan instanssina
6. kontrolleri asettaa haetun resurssin instanssimuuttujaan <code>@department</code>
7. kontrolleri tallettaa haetun laitoksen id:n muuttujaan <code>session</code>, jolloin se on olemassa sessio-muuttujassa samalta selaimelta tehtävissä myöhemmissä pyynnöissä
8. kontrollerin lopussa suoritetaan oletusarvoisen näkymätemplaten <code>views/departments/show.html.erb</code> renderöinti
9. template 'näkee' kontrollerin asettaman instanssimuuttujan <code>@department</code> kautta sivua vastaavan laitoksen
10. laitosta vastaava model-luokka on määritelty sisältämään joukon <code>Student</code>-luokan olioita (has many...), joihin laitos pääsee käsiksi metodin <code>students</code> avulla
11. näkymätemplate renderöi laitoksen sivulle (laitoksen nimen lisäksi) each-iteraattorin avulla läpikäyden laitokseen liittyvät opiskelijat
12. näkymätemplaten renderöinnin seurauksena syntyy HTML-sivu, joka palautetaan selaimelle yhdessä HTTP-statuskoodin (200) kanssa

Täydet pisteet jos suunilleen jokainen vaihe oli mainittu tai kävi vastauksesta ilmi. Noin -0.5p jokaisen oleellisen vaiheen maininnan puutteesta.


## tehtävä 2

1. selain tekee HTTP POST -pyynnön osoitteeseen /departments. Pyynnön mukana välittyy tieto luodun laitoksen nimestä
2. routes.rb:n määrittelyn <code>post '/departments', to:'departments#create'</code> perusteella kutsutaan <code>DepartmentsController</code>:in metodia <code>create</code>
3. kontrolleri pääsee käsiksi lomakkeen lähettämiin tietoihin <code>params</code>-muuttujan avulla, käyttäen require- ja permit-metodeja, käytännössä tieto on hash muotoa <code>{ :name => "Philosophy" }</code>
4. kontrolleri luo uuden Department-olion lomakkeen tiedoilla ja tallettaa sen muuttujaan @department
5. kontrolleri pyytää olioa tallentumaan kutsumalla sen metodia save
6. tallennuksen yhteydessä suoritetaan modelin määrittelemät validoinnit, eli tarkistetaan onko maan nimi uniikki _ja_ pituudeltaan vähintään 3 merkkiä

jos talletus onnistuu eli olio on validi:

1. save palauttaa toden arvon
2. uudelleenohjataan käyttäjän selain kaikkien laitosten sivulle, käytännössä tämä tarkoittaa että HTTP-kutsuun vastataan statuskoodilla 302 ja tiedolla siitä, mihin urliin selaimen tulee tehdä HTTP GET 
3. selain siis tekee GET-pyynnön kaikkien laitosten sivulle. Sivulla näytetään myös kontrollerin määrittelemä 'flash'-viesti

jos talletus ei onnistu eli olio on epävalidi:

1. save palauttaa epätoden arvon
2. laitoksen luontiin tarkoitettu lomake 'new' _renderöidään_ uudelleen
3. validoinnin yhteydessä olioon on liitetty muuttuja <code>error</code>, jonka perusteella lomakkeelle renderöityvät validoinnin virheviestit
4. virheviesteillä varustettu lomake _palautetaan_ pyynnön tehneelle selaimelle

pisteytys:

* POST ja reititys oikealle metodille 1p
* formin tietojen aksessointi ja olion luominen 0.5p
* validointi (millä perusteella ja milloin) 1p
* redirect jos validi 1p 
  * piste edellytti että selitetään mitä redirectaus tarkoittaa
* renderöinti virheilmoituksilla 0.5p

## tehtävä 3

Pisteitä sai seuraavasti:
* Ongelmia: n+1 koska lazy load, inject vs tietokantataso 0,5p each
* Ratkaisuja: cache, includes (eager load), tietokantatason total_credits, uusi column total_credits, paging 0,5p each
* koodiesimerkki / konkreettinen selitys ainakin yhdestä tekniikasta 1p
* mainittu cachen ongelmat jos kertoi cachesta

Jos kirjoitti jotain, mikä ei ole totta, lähti pisteitä

## tehtävä 4
Pisteitä sai seuraavasti:

* 1p: luotu esim scaffoldilla kerho niin että näkyy attribuutit, esim
 - rails g scaffold Club name:string year:integer
 - TAI näytetty migraatio joka luo sen, jossa on create table 
 - TAI selitetty selkeästi millaiset attribuutit kerholla on, ja kerrottu että sen voi luoda esim scaffoldilla tai migraatiolla

* tajuttu, että pitää tehdä liitostaulu 0,5p
* liitostaulussa foreign keyt student_id ja club_id 0,5p
 - kelpaa jos teki scaffoldilla tai migraatiolla, tai kertoi selkeästi että idt tarvitaan

* has_many välitauluolio ja välitauluissa belongs_to oikein 1p


Jos kirjoitti jotain, mikä ei ole totta, lähti pisteitä

## tehtävä 5

* Mitä tapahtuu kun selaimesta mennään osoitteeseen _http://localhost:3000_

Tiedostossa _routes.rb_ olevan määrittelyn

```ruby
root 'students#index'
```

takia suoritetaan opiskelijakontrollerin metodi <code>index</code> eli näytetään kaikkien opiskelijoiden lista

* Selitä miten sovelluksen toiminta muuttuu, kun sovelluksen _jokaiseen_ näkymään lisätään seuraava:

```ruby
 <%= session[:last] %>
```

Mentäessä yksittäisen laitoksen sivulle, eli osoitteeseen, joka on muotoa _departments/42_ tallentaa kontrollerimetodi  haetun laitoksen id:n (esimerkissä 42) muuttujaan <code>session</code>, jolloin se on olemassa sessio-muuttujassa samalta selaimelta tehtävissä myöhemmissä pyynnöissä. Sessiomuuttuja on abstraktio selaimen cookiesta, eli käytännössä sessiossa oleva data on talletettuna käyttäjän selaimen cookieen.

Eli jokaiselle (poislukien uuden yksittäisen laitoksen) sivulle mentäessä renderöityy 42. Kun käyttäjä menee jonkin toisen yksittäisen laitoksen sivulle, vaihtuu sessioon talletettu, ja kaikilla sivuilla näytetty id.

* Mitä tapahtuu kun suoritetaan komento <code>rspec spec<code/>

Suoritetaan 2 testiä eli _speciä_ sisältävä testikoodi. Ennen molempia testejä suoritetaan <code>before :each</code>-lohkon koodi, joka luo tietokantaan yhden laitoksen, jolla on yksi opiskelija.

Ensimmäisessä testissä mennään kaikkien laitosten sivulle ja etsitään sieltä alustuslohkossa luodun laitoksen tietoja. Testi menee läpi.

Toisessa testissä mennään laitosten luomissivulle ja luodaan uusi laitos. Tämän jälkeen tarkistetaan, että sovelluksen tietokannassa on yksi laitos. Testi ei mene läpi, sillä alustuslohko on myös luonut tietokantaan laitoksen. 

Arvostelu: jokaisesta kohdasta yksi piste.