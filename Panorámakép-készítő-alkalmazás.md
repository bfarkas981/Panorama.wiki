A panoráma kép készítés alapja két egymást követő kép illesztése. 
Lépések:
* Az 1. és 2. kép illesztése teljes képbe (fullImage)
* Teljes kép és 3. kép illesztése teljes képbe.
* Teljes kép és 4. kép illesztése teljes képbe.
* Teljes kép és n. kép illesztése teljes képbe.

Az alkalmazás indulásakor betölti a konstansként megadott számú könyvtárból a képeket.

`TESTPATH="3"    # 1/2/3/4/5/6/7/8 Ebből a könyvtárból veszi a képeket`

A képek betöltésekor ezeket a kiterjesztéseket veszi figyelembe az alkalmazás

`INCLUDED_EXTENSIONS = ['JPG', 'bmp', 'png', 'gif']`

A consolra kiírásra kerülnek a beolvasott képek:

`Start application:  Panoráma kép készítő alkalmazás`

`Path:  C:\Learn\Phyton\Panorama\source\test\3`

`['1_2.jpg', '1_3.jpg']`

`1 :  1_2.jpg`

`2 :  1_3.jpg`

Ezt követően elkezdi az alkalmazás összeilleszteni a képeket.
A teljes kép mérete az összeillesztés után kiírásra kerül:

`FullImage (X,Y):  467 349`

`FullImage (X,Y):  976 349`

## Két kép illesztése


Két kép illesztésekor át kell adni a forrás illetve a cél képet. Tehát melyik képet illessze melyikhez. Ha valamelyik mérete <=1 akkor a másik lesz a visszatérő kép, tehát ez kerül a teljes képbe. Debug mód esetén a sarokpontok és a köztük lévő kapcsolat is megjelenik a képen.

`def mergeTwoImage(imgDest, imgSource, isDebug=False)`

![](https://github.com/bfarkas981/Panorama/blob/master/docs/twoImages.JPG)

Két kép illesztése az alábbi főbb lépésekből áll:
1. Rarokpontok detektálása és leíró adatok megállapítása a két képben.
2. Két kép egyeztetése a leírók alapján
3. RANSAC algoritmus használatával egy homográfiai mátrix becslése a hozzáillő tulajdonságvektorok segítségével. Homográfiai mátrix tartalmazza, hogy milyen irányú és mértékű mozgatást kell végezni a második képpel X,Y és Z irányban, hogy illeszkedjen az első képhez. Z irányú transzformációra jelen esetben nincs szükség.
4. Mátrix alapján a második kép transzformálása. Jelen esetben X,Y irányú eltolása. 

Összeillesztett kép (DEBUG mód):
![](https://github.com/bfarkas981/Panorama/blob/master/docs/mergedImages.JPG)

## Eredmények megjelenítés

Az eredeti képek és az összeillesztett panorámakép matplotlib plotteren jelenik meg. Felső sorban az eredeti képek, alsó sorban pedig teljes szélességben a panorámakép.

![](https://github.com/bfarkas981/Panorama/blob/master/docs/resultDisplay.JPG)