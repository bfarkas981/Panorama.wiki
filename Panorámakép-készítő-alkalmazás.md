A panoráma kép készítés alapja két egymást követő kép illesztése. 
Lépések:
* Az 1. és 2. kép illesztése teljes képbe (fullImage)
* Teljes kép és 3. kép illesztése teljes képbe.
* Teljes kép és 4. kép illesztése teljes képbe.
* Teljes kép és n. kép illesztése teljes képbe.

Annyi kép kerül összeillesztésre, amennyi található az adott könyvtárban.

![](https://github.com/bfarkas981/Panorama/blob/master/docs/activity.png)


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

1. Képek konvertálás szürkeárnyalatos képpé sarokpontok detektálásához. Erre azért van szükség, hogy minden pixel RGB kódja azonos R, G és B értékkel szerepeljen, így csak az egy színre kell elvégezni a detektálást. Ez az átalakítás nincs hatással a kimenetre, tehát a kész kép továbbra is színes marad.

   `gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)`

2. Sarokpontok detektálása és leíró adatok megállapítása a két képben ORB segítségével. Az ORB lényegében a FAST kulcspont detektor és a BRIEF leíró kombinációja, számos változtatással a teljesítmény növelése érdekében.  

    `orb = cv2.ORB_create()`
    `kps, features = orb.detectAndCompute(gray,None)`

3. Két kép egyeztetése a leírók alapján. Az egyezés vizsgálata a CV2 BruteForce egyezéskereséssel történik a korábban kapott sarokpont információk alapjám.

    `matcher = cv2.DescriptorMatcher_create("BruteForce")`

    `rawMatches = matcher.knnMatch(featuresA, featuresB, 2)`

Két kép illesztéséhez legalább 4 megegyező sarokpont szükséges. RANSAC algoritmus használatával egy homográfiai mátrix készül a hozzáillő tulajdonságvektorok segítségével. Homográfiai mátrix tartalmazza, hogy milyen irányú és mértékű mozgatást kell végezni a második képpel X,Y és Z irányban, hogy illeszkedjen az első képhez. Z irányú transzformációra jelen esetben nincs szükség.

     `(H, status) = cv2.findHomography(ptsA, ptsB, cv2.RANSAC,reprojThresh)`

4. Mátrix alapján a második kép transzformálása. Jelen esetben X,Y irányú eltolása. 

Összeillesztett képen DEPUG módban megjelennek a kulcspontok és a köztük lévő kapcsolat is.
![](https://github.com/bfarkas981/Panorama/blob/master/docs/mergedImages.JPG)

## Eredmények megjelenítése

Az eredeti képek és az összeillesztett panorámakép matplotlib plotteren jelenik meg. Felső sorban az eredeti képek, alsó sorban pedig teljes szélességben a panorámakép.

![](https://github.com/bfarkas981/Panorama/blob/master/docs/resultDisplay.JPG)