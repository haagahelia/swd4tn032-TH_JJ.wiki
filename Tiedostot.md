# Tiedostojen lukeminen ja kirjoittaminen

## Tiedostoista ja suorituskyvystä

Suurten tiedostojen käsittely saattaa aiheuttaa merkittäviä suorituskykyhaasteita:

* kirjoittaessa tiedostoon yksittäiset kirjoitus- ja lukuoperaatiot ovat hitaita
* luettaessa tiedostosta koko sisällön lukeminen kerralla voi viedä paljon muistia.

Tiedostoja käsitellään usein erilaisten puskurien avulla:

* puskuriin voidaan kirjoittaa dataa pienissäkin palasissa, mutta puskurin sisältö tallennetaan levylle isommissa erissä
* tiedostoa luetaan kerralla isompi erä puskuriin, josta siitä hyödynnetään esim. rivi kerrallaan.

Vastaavia haasteita ja ratkaisuja hyödynnetään myös mm. tietoliikenneyhteyksissä.


## Tiedostojen käsittely 

Jos kirjoitettavaa tai luettavaa on kohtuullinen määrä, ei puskureita ole välttämätöntä käyttää. Tiedosto voidaan kirjoittaa kerralla esimerkiksi listasta merkkijonoja tai tiedosto voidaan lukea listaksi merkkijonoja. Yksinkertainen standardikirjaston luokka tiedostojen lukemiseen ja kirjoittamiseen on [java.nio.file.Files](https://docs.oracle.com/javase/9/docs/api/java/nio/file/Files.html).

```java
// Tiedoston alun import-käskyt:
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.nio.charset.StandardCharsets;
```

## Tiedoston lukeminen

Tiedostoja käsiteltäessä on aina mahdollisuus siihen, että lukeminen epäonnistuu. Tiedostonkäsittelyssä yleinen `IOException`-poikkeus on sen vuoksi ns. tarkastettu poikkeus, eli siihen täytyy aina varautua try/catch-rakenteella:

```java
Path tiedostonPolku = Paths.get("luettava_tiedosto.txt");

try {
    // readAllLines palauttaa kaikki rivit List<String>-listana. Tiedoston polun
    // lisäksi metodille kannattaa määritellä tiedoston merkistökoodaus (UTF-8):
    List<String> rivit = Files.readAllLines(tiedostonPolku, StandardCharsets.UTF_8);

    System.out.println("Tiedostosta luettiin rivit:");
    for (String rivi : rivit) {
        System.out.println(rivi);
    }

} catch (IOException e) {
    System.out.println(e);
}
```

## Tiedostojen kirjoittaminen

```java
Path tiedostonPolku = Paths.get("kirjoitettava_tiedosto.txt");

try {
    // Tiedostoon kirjoitetaan listalla olevat rivit:
    List<String> rivit = Arrays.asList("Rivi 1", "Rivi 2");

    // Files.write kirjoittaa listan sisällön riveittäin annettuun tiedostoon
    Files.write(tiedostonPolku, rivit, StandardCharsets.UTF_8); // muista merkistökoodaus!

    System.out.println("Tiedosto kirjoitettiin onnistuneesti!");

} catch (IOException e) {
    System.out.println(e);
}
```

Yllä olevan koodin suorituksen jälkeen tiedostojärjestelmässä on uusi tiedosto *"kirjoitettava_tiedosto.txt"* seuraavalla sisällöllä:

```
Rivi 1
Rivi 2
```


# MerkistÃ◦t (merkistöt)

Eri kielialueilla on perinteisesti ollut tarve hyvin erilaisille kirjainmerkeille. Siksi niissä on kehitetty erilaisia merkistöjä, joissa tietyllä bittijonolla on eri keskenään eri merkitys. Nykypäivänä suositellaan käytettäväksi UTF-8 -nimistä merkistöä, joka sisältää merkittävän osan maailmalla käytetyistä merkeistä, kuten 請 ja ✌️. UTF-8:n suosio on noussut erittäin voimakkaasti ja myös tämä tiedosto on kirjoitettu UTF-8:lla.

![Share of web pages with different character encoding](https://upload.wikimedia.org/wikipedia/commons/c/c4/Utf8webgrowth.svg)

By Chris55 - Own work, CC BY-SA 4.0, https://commons.wikimedia.org/w/index.php?curid=51421096

Jotta ohjelmasi toimisi luotettavasti eri suoritusympäristöissä, kannattaa aina tiedostoja luettaessa ja kirjoitettaessa määritellä käytettävä merkistökoodaus:

```java
// Lukeminen:
Files.readAllLines(tiedostonPolku, StandardCharsets.UTF_8);

// Kirjoittaminen:
Files.write(tiedostonPolku, rivit, StandardCharsets.UTF_8);
```

Määrittelemällä tiedostojen merkistökoodauksen itse vältät ongelmat, jotka johtuvat siitä, että saman kirjaimen bittiesitykset vaihtelevat eri käyttöjärjestelmien oletusmerkistöillä.


### Koodaustehtävä

Kirjoita ohjelma `WordCount`, joka kysyy käyttäjältä tiedoston nimeä ja tulostaa kyseisessä tiedostossa olevien rivien, sanojen ja merkkien määrän. **Luettavan tiedoston on oltava Java-projektin juuressa.**

Riveksi lasketaan myös tyhjät rivit ja merkeiksi myös esimerkiksi välilyönnit. Sanojen laskemiseksi voit käyttää `String`-luokan `split`-metodia, jolla pilkot kunkin rivin välilyöntien kohdalta. Huomaa kuitenkin, että tyhjällä rivillä ei saa laskea yhtään sanaa, vaikka `split`-metodi palauttaakin yhden pituisen taulukon.

```
Anna tiedoston nimi: loremipsum.txt

Tiedostossa on:
2 riviä
8 sanaa
55 merkkiä
esimerkkisuoritus
```

Yllä olevassa esimerkkisuorituksessa luettiin seuraava tekstitiedosto *loremipsum.txt*:

```
Lorem ipsum dolor sit amet,
consectetur adipiscing elit.
```
*loremipsum.txt*


---

Tämän oppimateriaalin on kehittänyt Teemu Havulinna ja se on lisensoitu [Creative Commons BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/) -lisenssillä. 