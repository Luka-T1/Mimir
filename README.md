# Mimir

Mimir je programski jezik za učenje, zasnovan na miniC-u. Cilj je da korisnik napiše program kako ume, a da ga jezik dovede do ispravnog oblika, objasni svaku ispravku i pokaže kako se program prevodi, korak po korak.

> Projekat je na početku. U repozitorijumu je za sada samo lekser i još ne može da se prevede sam.

## Šta postoji sada

`micko.l` je lekser napisan u flex-u. U odnosu na polaznu verziju:

- `a-1` se čita kao oduzimanje, a ne kao ime i broj `-1`,
- broj može da ima više od 10 cifara, pa opseg proverava kompajler,
- prihvataju se fajlovi sa Windows krajem reda.

## Šta je u planu

1. Ispravan kompajler: parser, tabela simbola, generisanje koda i rekurzija.
2. Petlje, više parametara, globalne promenljive i prikaz prevođenja u terminalu.
3. Komentari kao namera: jezik poredi šta program radi sa onim što je korisnik napisao u komentaru i pita kad se ne slažu.
4. Slobodan unos: AI sloj ispravlja zapis, ali ne menja logiku programa.
5. Nizovi, tekst, ispis i unos, datoteke.

Primer za treću tačku, koji još ne radi:

```c
// ide do 10
for (i = 1; i <= 11; i++)
  zbir = zbir + i;
```

Mimir bi ovde pitao da li petlja treba da stane na 10 ili na 11.

## Kako radi

Izvorni kod prolazi kroz lekser (flex) i parser (bison), a rezultat je hipotetski asembler koji izvršava simulator `hipsim`.

## Poreklo

Polazna osnova su miniC i kompajler micko sa vežbi iz predmeta Programski prevodioci na Fakultetu tehničkih nauka u Novom Sadu.
