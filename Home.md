# PLAN

1. O programie + różne rzeczy do pokazania:
    + kto się zna na CE
    + kto się zna na ArcGISie
    + modelowanie 3D

    - Warszawa podziemna
    - Lotnisko
    - Kazimierz

2. Tworzenie nowego projektu
3. Logowanie do AGOL
4. Kwestia układu współrzędnych
EPSG3857
5. Pobieranie danych z AGOL
6. Dodawanie danych SHP
* import
* sprawdzanie układu współrzędnych
* poprawianie położenia
7. Dodawanie modeli 3d - na przykładzie sketchup werehouse + obj
8. CGA
* CGA - tekstury [piszemy]
* CGA - roślinność [używamy istniejące]
9. DODATKI
* Woda
* Prezentacja
* Pobieranie projektów
* Help




# DO POKAZANIA
[Port lotniczy](https://www.arcgis.com/home/item.html?id=a61cc5568c7941febdb192df9c2473f0)

[Kazimierz](https://www.arcgis.com/apps/CEWebViewer/viewer.html?3dWebScene=fa3f7016bdfa4f25a6e69dd151f9a918)

[Warszawa](https://www.arcgis.com/apps/Cascade/index.html?appid=787e2654925248ba9a867e0f2cc33dd0&fbclid=IwAR2FUZR0QshYyK9EzV4cG92ahbgIvIqrdt-KaAPFZZ2GpcXwwXntkuNa0xk)

# CGA

### BUDYNKI

```
attr building_levels = 0
attr height = building_levels*3.5
const wall_tex = "models/grafiki/facade.jpg"

Lot --> extrude(height) building
building --> comp(f) { side : FrontFacade | top : Top}
FrontFacade -->
    setupProjection(0, scope.xy, 5.25, 5.5, 5)
	texture("models/grafiki/facade.jpg")
	projectUV(0)

Top -->
	setupProjection(0, scope.xy, 5.25, 5.5, 5)
	texture("models/grafiki/dach.jpg")
	projectUV(0)
```

### CGA DRZEWA
[Biblioteka roślinności](https://www.arcgis.com/home/item.html?id=0fd3bbe496c14844968011332f9f39b7)

# DODATKI
### WODA
1. import pliku shape
2. 




