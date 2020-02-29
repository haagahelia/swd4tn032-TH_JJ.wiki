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

Nyt vertailu `equals`-metodilla tuottaa odotetun tuloksen:

```java
Tuote maito1 = new Tuote("Maito");
Tuote maito2 = new Tuote("Maito");

System.out.println(maito1.equals(maito2)); // true
```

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

## Miten Java järjesti oliot?

`Collections.sort` kutsuu jokaisen listan arvon `compareTo`-metodia, ja järjestää arvot vertailujen tulosten mukaan:

```java
String eka = "Maija";
String toka = "Aatami";

// Kutsutaan String-luokan compareTo-metodia:
int tulos = eka.compareTo(toka);
```
Jos se olio, jonka metodia kutsuttiin on järjestyksessä ensin, `compareTo` palauttaa negatiivisen luvun. Jos taas parametrina annettu olio on järjestyksessä ensin, `compareTo` palauttaa positiivisen luvun. Muussa tapauksessa palautetaan 0.

Edellä oleva rivi `"Maija".compareTo("Aatami")` palauttaa arvon 12, eli `"Maija"` on aakkosissa `"Aatami"`:n jälkeen.

```java
int tulos = eka.compareTo(toka);

if (tulos < 0) {
    System.out.println(eka + " < " + toka);
} else if (0 < tulos) {
    System.out.println(eka + " > " + toka);
} else {
    System.out.println(eka + " == " + toka);
}
```

Edellä esitetyillä arvoilla "Maija" ja "Aatami" yllä oleva koodi tulostaa `Maija > Aatami`.


## Itse määritelty vertailuoperaatio (edistynyttä sisältöä 🌶️)

Merkkijonojen vertailu ei kuitenkaan huomioi luonnostaan oikein eri kirjainkokoja tai eri kielissä olevia paikallisia merkkejä (ä, ö, å):

```java
List<String> nesteet = Arrays.asList("maito", "Vesi", "bensa", "Limu");
Collections.sort(nesteet);

System.out.println(nesteet); // Väärin: [Limu, Vesi, bensa, maito]
```

Jos haluamme vaikuttaa järjestämisessä käytettävään logiikkaan, voimme määritellä vertailuoperaatiot myös itse:

```java
Collections.sort(nesteet, String::compareToIgnoreCase);

System.out.println(nesteet); // Oikein: [bensa, Limu, maito, Vesi]
```

Yllä siis `Collections.sort`-metodille annetaan toisena parametrina `String::compareToIgnoreCase`, joka on ns. **metodiviittaus**. Metodiviittauksen avulla `sort` käyttää vertailemiseen muuta metodia kuin oletuksena käytettävää `compareTo`-metodia. Lue lisää osoitteesta: https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html


## Listan järjesteleminen omilla luokilla (edistynyttä sisältöä 🌶️🌶️)

Tutustu Javan `Comparator.comparing`-metodiin, jonka avulla voit määritellä vertailijan kutsumaan mitä tahansa oman luokkasi metodia olioiden järjestämiseksi: https://www.baeldung.com/java-8-comparator-comparing. Tällä kurssilla sinun kannattaa lukea artikkelista kohta [3.1. Key Selector Variant](https://www.baeldung.com/java-8-comparator-comparing#1-key-selector-variant) ja sitä aikaisemmat, mutta ei välttämättä tätä kohtaa pidemmälle.

Kun vertailemme merkkijonoja, voisimme toteuttaa kirjainkoosta riippumattoman järjestämisen vertailemalla ainoastaan pienellä kirjoitettuja merkkijonoja. `Comparator.comparing`-metodille voidaan tässä tapauksessa antaa metodiviittaus `String::toLowerCase`, jolloin `sort` käyttää vertailussa `toLowerCase`-metodien palauttamia arvoja:

```java
Collections.sort(nesteet, Comparator.comparing(String::toLowerCase));

System.out.println(nesteet); // Oikein: [bensa, Limu, maito, Vesi]
```

Toteuta nyt kurssin esimerkkiprojektiin `Contact`-olioiden järjestäminen aakkosjärjestykseen nimen mukaan siten, että `Comparator.comparing`-metodi saa parametrinaan metodiviittauksen `Contact`-luokan `getName`-metodiin.

---

Tämän oppimateriaalin on kehittänyt Teemu Havulinna ja se on lisensoitu [Creative Commons BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/) -lisenssillä. 