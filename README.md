# Mimir

Mimir je programski jezik bez grešaka, formulisan za korisnika, davajući mu mogućnost da prodje kroz proces kompaljiranja svog programa od nule i sa razumevanjem, jezik je zasnovan na miniC-u. Cilj je da korisnik napiše program u kom god obliku, a da ga jezik formalizuje, objasni svaku ispravku i pokaže kako se program prevodi, korak po korak.

> Projekat je na početku.

## Šta postoji sada

`micko.l` je lekser napisan u flex-u. 

## Šta je u planu

1. Ispravan kompajler: parser, tabela simbola, generisanje koda i rekurzija.
2. Petlje, više parametara, globalne promenljive i prikaz prevođenja u terminalu.
3. Komentari kao namera: jezik poredi šta program radi sa onim što je korisnik napisao u komentaru i pita kad se ne slažu.
4. Slobodan unos: AI sloj ispravlja zapis, ali ne menja logiku programa.
5. Nizovi, tekst, ispis i unos, datoteke.

## Kako radi

Izvorni kod prolazi kroz lekser (flex) i parser (bison), a rezultat je hipotetski asembler koji izvršava simulator `hipsim`.

## Poreklo

Polazna osnova su miniC i kompajler micko sa vežbi iz predmeta Programski prevodioci.
