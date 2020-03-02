## Olioiden vertaileminen

Kuten merkkijonoja käsiteltäessä huomasimme, merkkijonojen vertailu `==`-operaattorilla vertailee olioviittauksia eikä merkkijonojen sisältöä:

```java
public class OlioidenVertailu {

    public static void main(String[] args) {
        String hauki1 = new String("Hauki");
        String hauki2 = new String("Hauki");

        System.out.println(hauki1 == hauki2); // tulostaa __false__
    }
}
```

Merkkijonoja vertaillaankin aina `equals`-metodilla. Jos haluamme vertailla esim. omaa luokkaa "Tuote", tuotteita vertailtaessa törmäämme samaan ongelmaan `==`-operaation kanssa:

```java
public class Tuote {
    private String nimi;

    public Tuote(String nimi) {
        this.nimi = nimi;
    }
}
```

```java
Tuote maito1 = new Tuote("Maito");
Tuote maito2 = new Tuote("Maito");

System.out.println(maito1 == maito2); // false
System.out.println(maito1.equals(maito2)); // false
```

`maito1 == maito2`-vertailu ei toimi, koska operaatio vertailee **ovatko oliot samat**, eikä huomioi olioiden sisältöä lainkaan. 

### Oman `equals`-metodin toteuttaminen

Edellä esitetty `maito1.equals(maito2)`-vertailu ei toimi, koska `equals` vertailee oletuksena olioita samalla tavalla kuin `==`. Voimme kuitenkin määritellä aivan oman tapamme vertailla `Tuote`-olioita määrittelemällä oman `equals`-metodin:

```java
public class Tuote {
    private String nimi;

    public Tuote(String nimi) {
        this.nimi = nimi;
    }

    @Override
    public boolean equals(Object toinen) {
        // Vertaillaan olioiden merkkijonoesityksiä. Jos ovat samat, myös oliot tulkitaan samoiksi:
        return this.toString().equals(toinen.toString());
    }

    @Override
    public String toString() {
        return "Tuote [nimi=" + nimi + "]";
    }
}
```

Huomaa, että metodi ylikirjoittaa Javan standardikirjaston metodin, minkä vuoksi sen otsikon on oltava täsmälleen samanlainen kuin standardikirjastossa: `public boolean equals(Object toinen)`. Metodin on siis oltava julkinen oliometodi (ei static), joka palauttaa totuusarvon ja saa parametrinaan minkä tahansa toisen olion.

Yllä olevassa esimerkkikoodissa `equals`-metodi on toteutettu siten, että siellä vertaillaan Tuote-olion ja annetun toisen olion merkkijonoesityksiä. Jos merkkijonot ovat samat, myös oliot tulkitaan samoiksi:

```java
@Override
public boolean equals(Object toinen) {
    // Vertaillaan olioiden merkkijonoesityksiä. Jos ovat samat, myös oliot tulkitaan samoiksi:
    return this.toString().equals(toinen.toString());
}
```

Nyt vertailu `equals`-metodilla tuottaa odotetun tuloksen:

```java
Tuote maito1 = new Tuote("Maito");
Tuote maito2 = new Tuote("Maito");

System.out.println(maito1.equals(maito2)); // true
```

**Huom!** Olioiden vertailu vertailemalla niiden merkkijonoesityksiä ei ole paras mahdollinen tapa vertailla olioiden samankaltaisuutta. Paremmat vertailut edellyttäisivät, että tutkisimme mitä tyyppiä metodin parametrina saama arvo `toinen` on:

```java
public boolean equals(Object toinen) {
    // onko vertailtava toinen-olio myös Tuote vai jotain muuta tyyppiä?
}
```

Tällä kurssilla emme kuitenkaan perehdy perintään ja tyyppimuunnoksiin, joiden ymmärtäminen olisi tarpeellista, mikäli haluaisimme selvittää toisen olion oikean tyypin ja käsitellä sitä `Tuote`-oliona.


### `equals` ja `contains`

`equals`-metodilla on Javan standardikirjastossa paljon muutakin käyttöä kuin kahden arvon vertailu. Sitä hyödynnetään mm. etsiessä olioita listoilta:

```java
List<Tuote> tuotteet = List.of(new Tuote("Maito"), new Tuote("Piimä"), new Tuote("Leipä"));
boolean sisaltaaLeivan = tuotteet.contains(new Tuote("Leipä"));

System.out.println(sisaltaaLeivan); // true
```

`contains`-metodi kutsuu sisäisesti jokaisen listalla olevan olion `equals`-metodia selvittääkseen, onko annettu arvo listalla. Toteuttamamme `equals`-metodi toimii nyt yhdessä `contains`-metodin kanssa ja tuote `new Tuote("Leipä")` löytyy listalta.

Lue sivu ["Olioiden samankaltaisuus"](https://ohjelmointi-19.mooc.fi/osa-6/3-olioiden-samankaltaisuus) saadaksesi lisätietoa olioiden vertailusta ja `equals`-metodin toteuttamisesta.

## Järjestäminen ja Collections.sort

Oletetaan, että meillä on lista, jossa on neljä nimeä sekajärjestyksessä:

```java
List<String> nimet = Arrays.asList("Maija", "Matti", "Arja", "Aatami");
```

Tiedämme listojen yhteydestä, että Javassa on valmiina tapa vertailla ja järjestellä olioita:

```java
Collections.sort(nimet);

// Nimet ovat nyt aakkosjärjestyksessä:
System.out.println(nimet); // [Aatami, Arja, Maija, Matti]
```

Nimet oli helppoa laittaa järjestykseen `Collections.sort`-metodin avulla!


## Miten Java järjesti oliot? 

`Collections.sort` osasi järjestää merkkijonot kasvavaan järjestykseen, koska `String`-luokka on yhteensopiva `Comparable`-tyypin kanssa. Kaikki `Comparable`-oliot osaavat vertailla omaa järjestystään suhteessa toiseen saman luokan olioon. Tämä johtaa siihen, että `Collections.sort` osaa asetella merkkijonot oikeaan järjestykseen.


### `compareTo`-metodi

Kaikkiin `Comparable`-luokkiin on tehty valmiiksi `compareTo`-niminen metodi, jonka avulla voidaan vertailla kahden olion keskenäistä järjestystä. `Collections.sort` kutsuu sisäisesti jokaisen merkkijonon  `compareTo`-metodia ja järjestää arvot vertailujen tulosten mukaan.

Voimme halutessamme myös itse kutsua `compareTo`-metodia ja tutkia sen tuloksia:

```java
String eka = "Maija";
String toka = "Aatami";

// Kutsutaan String-luokan compareTo-metodia:
int tulos = eka.compareTo(toka);

System.out.println(tulos); // tulostaa 12
```

`compareTo` palauttaa aina kokonaisluvun, josta päätellään, kumpi arvoista tulee järjestyksessä ensin. Jos se olio, jonka metodia kutsuttiin on järjestyksessä ensin, `compareTo` palauttaa negatiivisen luvun. Jos taas parametrina annettu olio on järjestyksessä ensin, `compareTo` palauttaa positiivisen luvun. Muussa tapauksessa palautetaan 0.

Edellä oleva rivi `"Maija".compareTo("Aatami")` palauttaa arvon 12, eli `"Maija"` on aakkosissa `"Aatami"`:n jälkeen. Seuraavat esimerkit näyttävät kaikki kolme erilaista tulosta:

```java
System.out.println("a".compareTo("x")); // -23 on negatiivinen, eli a tulee ennen x:ää
System.out.println("w".compareTo("b")); // 21 on positiivinen, eli w tulee b:n jälkeen
System.out.println("t".compareTo("t")); // tulos on nolla, eli merkkijonot ovat "yhtäsuuret"
```

Vertailun tulosta voidaan käyttää kuin mitä tahansa arvoa:

```java
String eka = "Maija";
String toka = "Aatami";

int tulos = eka.compareTo(toka);

if (tulos < 0) {
    System.out.println(eka + " < " + toka);
} else if (0 < tulos) {
    System.out.println(eka + " > " + toka);
} else {
    System.out.println(eka + " == " + toka);
}
```

Edellä esitetyillä arvoilla yllä oleva koodi tulostaa `Maija > Aatami`.


## Omien olioiden järjestäminen

Jos yritämme järjestää oman `Contact`-luokan oliot `Collections.sort`-metodin avulla, saamme seuraavan virheilmoituksen:

> The method sort(List&lt;T&gt;) in the type Collections is not applicable for the arguments (List&lt;Contact&gt;)

Tämä johtuu siitä, että **luokkamme ei ole yhteensopiva `Comparable`-tyypin kanssa**. `Collections.sort`-metodi ei siis pysty vertailemaan olioitamme keskenään.

Onneksi on myös muita helppoja tapoja vertailla ja järjestää olioita kuin `Comparable` ja `compareTo`.


## Vaihtoehtoiset vertailuoperaatiot `Collections.sort`-metodilla

Merkkijonojen vertailu `compareTo`-metodilla ei huomioi luonnostaan oikein eri kirjainkokoja tai eri kielissä olevia paikallisia merkkejä (ä, ö, å):

```java
List<String> nesteet = Arrays.asList("maito", "Vesi", "ketsuppi", "bensa", "Limu");
Collections.sort(nesteet);

System.out.println(nesteet); // Väärin: [Limu, Vesi, bensa, ketsuppi, maito]
```

Onneksi `String`-luokasta löytyy tähän tarkoitukseen sopiva valmis `compareToIgnoreCase`-metodi. Kun haluamme käyttää tätä metodia oletusmetodin sijasta, voimme määritellä vertailussa käytettävän metodin `Collections.sort`-kutsun toisena parametrina:

```java
// kerrotaan, että vertailussa halutaan käyttää String-luokan compareToIgnoreCase-metodia:
Collections.sort(nesteet, String::compareToIgnoreCase);

System.out.println(nesteet); // oikea aakkosjärjestys: [bensa, ketsuppi, Limu, maito, Vesi]
```

Yllä `Collections.sort`-metodille annetaan toisena parametrina `String::compareToIgnoreCase`, joka on ns. **metodiviittaus**. Metodiviittauksessa esiintyy ensin luokan nimi, sitten kaksi kaksoispistettä `::` ja lopuksi metodin nimi. Huomaa, että metodia **ei suoriteta** omassa koodissa, vaan se annetaan parametrina. **Siksi metodin nimen jälkeen ei kirjoiteta sulkuja** `()`.

Metodiviittauksen avulla `sort` käyttää vertailemiseen antamaamme metodia oletuksena olevaa `compareTo`-metodia. Lue lisää osoitteesta: https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html


## Listan järjesteleminen omilla luokilla (edistynyttä sisältöä 🌶️)

Vaikka oma `Contact`-luokkamme ei ollut sellaisenaan yhteensopiva `Collections.sort`-metodin kanssa, voimme ohittaa tämän ongelman antamalla listan lisäksi vertailuoperaation.

Tutustu Javan `Comparator.comparing`-metodiin, jonka avulla voit määritellä vertailijan kutsumaan mitä tahansa oman luokkasi metodia olioiden järjestämiseksi: https://www.baeldung.com/java-8-comparator-comparing. Tällä kurssilla sinun kannattaa lukea artikkelista kohta [3.1. Key Selector Variant](https://www.baeldung.com/java-8-comparator-comparing#1-key-selector-variant) ja sitä aikaisemmat, mutta ei välttämättä tätä kohtaa pidemmälle.

`Comparator.comparing`-metodille voidaan antaa metodiviittaus mihin tahansa metodiin, jolloin `sort` käyttää vertailussa juuri tuon metodin palauttamia arvoja. Voisimme sen avulla esimerkiksi järjestää merkkijonot pituusjärjestykseen vertailemalla merkkijonojen pituuksia, jotka selviävät `length()`-metodin avulla: `Comparator.comparing(String::length)`.

`Collections.sort` siis käyttää järjestämisessä `Comparator`-oliota, joka vertaa merkkijonojen pituuksia toisiinsa:

```java
// tehdään järjestely merkkijonojen length-metodin mukaan:
Collections.sort(nesteet, Comparator.comparing(String::length));

System.out.println(nesteet); // kasvava pituusjärjestys: [Limu, Vesi, bensa, maito, ketsuppi]
```

### Contact-olioiden järjesteleminen nimen mukaan (edistynyttä sisältöä 🌶️)

Toteuta nyt kurssin esimerkkiprojektiin `Contact`-olioiden järjestäminen aakkosjärjestykseen nimen mukaan siten, että `Comparator.comparing`-metodi saa parametrinaan metodiviittauksen `Contact`-luokan `getName`-metodiin. Älä turhaan huolehdi nimien kirjainkoosta, niiden huomioiminen tekee tehtävästä astetta haastavamman.

---

Tämän oppimateriaalin on kehittänyt Teemu Havulinna ja se on lisensoitu [Creative Commons BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/) -lisenssillä. 