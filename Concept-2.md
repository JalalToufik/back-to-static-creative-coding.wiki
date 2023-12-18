# 1. Analyseren

## Concept Roulette

<img width="1252" alt="Scherm­afbeelding 2023-12-11 om 15 20 44" src="https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/e7fa2e19-edae-4a41-8da4-4019f4023c89">

* Syzygal: Het woord "syzygal" is gerelateerd aan "syzygy," wat een astronomische term is die verwijst naar de uitlijning van drie hemellichamen, meestal de zon, de maan en de aarde. In bredere zin kan het verwijzen naar elke rechte lijn configuratie van hemellichamen.

* Scandinavian: "Scandinavisch" verwijst naar de culturele, historische en taalkundige regio in Noord-Europa, waaronder landen als Zweden, Noorwegen, Denemarken, Finland en IJsland. Scandinavisch design staat bijvoorbeeld bekend om zijn eenvoud, minimalisme en functionele aspecten.

* Modernist: "Modernistisch" verwijst naar een culturele, artistieke en intellectuele beweging die opkwam aan het einde van de 19e en het begin van de 20e eeuw. Modernisme wordt gekenmerkt door het breken met traditionele stijlen en het verkennen van nieuwe vormen van expressie. Het heeft verschillende vakgebieden beïnvloed, waaronder kunst, literatuur, architectuur en design.

* Radial Layout: Een "radiale indeling" is een ontwerp- of organisatieopstelling waarbij elementen zijn gepositioneerd rond een centraal punt, uitstralend in een circulair of radiaal patroon. Deze opstelling wordt vaak gebruikt in grafisch ontwerp, gebruikersinterfaces, datavisualisatie en organisatiestructuren om een visueel aantrekkelijke en georganiseerde schikking te creëren.

## Moodboard

* Hier heb ik inspiratie opgehaald op de termen die ik heb gekregen uit de roulette. 

<img width="506" alt="Scherm­afbeelding 2023-12-12 om 21 52 54" src="https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/3d76820d-e8e2-4bde-ab6b-ffac202f1023">

***


# 2. Ontwerpen

## Breakdown schets

* Hier heb ik mijn breakdown geschetst aan de hand van mijn analyse die ik heb gemaakt op mijn nieuwe thema:

![image](https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/3ec3994b-1bfc-4e32-a92e-f624ac77b544)


## Figma design

* Hier ben ik in Figma gaan ontwerpen naar aanleiding van mijn gekregen thema. Hierbij mijn eerste versie:

![image](https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/2ea4befa-b31b-4658-b074-189e0f55d4aa)

* Vond het nog best saai dus heb er nog een achtergrond bij gedaan: 

![image](https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/fc331e86-37b8-4d42-8853-86ff44f2c882)



***

# 3. Bouwen

* Ik ben mijn site verder gaan opzetten in drie concepten, waarbij ik dus nu mijn ontwerp ga bouwen op de pagina: Concept 2. Dit heb ik gedaan doormiddel van de radial design die ik heb ontworpen nu toe te passen in HMTL/CSS. 

* Voor de radial cirkel, ben ik `clamp` gaan gebruiken, zo dat deze aardig responsive is. Ik begreep dit in eerste instantie niet zo goed, maar nu wel stukken beter:

```
    .circle{
        position: absolute;
        width: clamp(10em, 40vw, 35em);
        height: clamp(10em, 40vw, 35em);
        border-radius: 50%;
        background-color: #0B3A35;

        display: flex;
        justify-content: center;
        flex-wrap: wrap-reverse;
        align-content: flex-start;
    }
```

![Scherm­afbeelding 2023-12-18 om 11 58 24](https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/e1affc78-a916-4e57-bdac-9dbab540b68d)







***


# 4. Integreren 

***


# 5. Testen 

