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

## tehtävä 3

## tehtävä 4

## tehtävä 5