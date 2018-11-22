A panoráma kép készítés alapja két egymást követő kép illesztése. 
Lépések:
* Az 1. és 2. kép illesztése teljes képbe (fullImage)
* Teljes kép és 3. kép illesztése teljes képbe.
* Teljes kép és 4. kép illesztése teljes képbe.
* Teljes kép és n. kép illesztése teljes képbe.

Két kép illesztése az alábbi főbb lépésekből áll:
1. Kulcspontok detektálása és helyi leírok kivonása a két képből.
2. Két kép egyeztetése a leírók alapján
3. RANSAC algoritmus használatával egy homográfiai mátrix becslése a hozzáillő tulajdonságvektorok segítségével.
4. Mátrix alapján a második kép transzformálása. Jelen esetben x,y irányú eltolása.


Az alkalmazás indulásakor betölti a konstansként megadott számú könyvtárból a képeket.
`TESTPATH="3"    # 1/2/3 Ebből a könyvtárból veszi a képeket`

A képek betöltésekor ezeket a kiterjesztéseket veszi figyelembe az alkalmazás
`INCLUDED_EXTENSIONS = ['JPG', 'bmp', 'png', 'gif']`

