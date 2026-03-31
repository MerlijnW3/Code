# Genetic Algorithms: Four Colour Problem (Europa)

Dit project is ontwikkeld als onderdeel van de minor Artificial Intelligence (PI7). Het doel is om het klassieke 'Graph Coloring Problem' op te lossen met behulp van een Genetisch Algoritme (GA), specifiek toegepast op het inkleuren van de kaart van Europa met maximaal vier kleuren.

## Projectoverzicht
In dit onderdeel is onderzocht hoe verschillende genetische operatoren (selectie, crossover, mutatie) de efficiëntie en betrouwbaarheid van het algoritme beïnvloeden bij het vinden van een geldige kleurstelling waarbij buurlanden nooit dezelfde kleur delen.

### Belangrijkste resultaten:
* **Optimale Configuratie:** De meest succesvolle combinatie bleek **Tournament Selection** in combinatie met **Uniform Crossover**.
* **Mutatie Strategie:** **Random Resetting** bleek essentieel voor het behouden van diversiteit in de populatie, met een succesrate van bijna 50%.
* **Prestaties:** De snelste oplossing werd gevonden in slechts 0,03 seconden. Een grotere populatie (100) bleek de betrouwbaarheid van het algoritme bijna te verdubbelen ten opzichte van een kleinere populatie.

## Installatie & Gebruik
1.  **Vereisten:**
    * Python 3.x
    * NumPy
    * Matplotlib & Seaborn (voor visualisatie)
    * Geopandas (voor het genereren van de ingekleurde kaart)
2.  **Uitvoering:** Open het Jupyter Notebook (`PI7_Deel_1.ipynb`) om de verschillende combinaties van algoritmen te testen, de succespercentages te analyseren en de uiteindelijke landkaart te visualiseren.

## Algoritme Details
* **Doel:** 4-kleurenstelling toepassen op >40 Europese landen.
* **Selectie:** Tournament Selection (meest effectief in tests).
* **Crossover:** Uniform Crossover (superieur aan Single-point crossover).
* **Mutatie:** Random Resetting.
* **Survivor Selection:** Elitism (behoud van de beste oplossingen).

## Auteur
**Merlijn Waaijer**
Onderdeel van Part 1: Genetic Algorithms.
