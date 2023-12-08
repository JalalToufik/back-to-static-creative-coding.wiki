# 1. Analyseren

## Concept Roulette

* Hier ben ik gaan rouletten naar mijn thema en hier kwam deze thema uit: `Gravitational post-apocaliptic text animation`

<img width="1246" alt="Scherm­afbeelding 2023-12-07 om 15 11 12" src="https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/34b212ae-5d88-4b67-bf9b-334447bd48e2">

* **Betekenis:** "Post-apocalyptisch" is een term die wordt gebruikt om een periode of setting te beschrijven die volgt op een apocalyptische gebeurtenis of ramp. Het verwijst naar de tijd na een ingrijpende en verwoestende gebeurtenis die aanzienlijke schade heeft toegebracht aan de samenleving, beschaving of de wereld als geheel.


## Moodboard

* Met de thema's `Gravitational` &  `Post-apocaliptic` ben ik inspiratie gaan verzamelen via `Printrest`. 

![Scherm­afbeelding 2023-12-07 om 15 09 50](https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/967f84fc-5914-4f00-853f-6eff04513ece)


***


# 2. Ontwerpen

## Concept schetsen 

* Schets jouw concept. Bedenk welke interacties, animaties en geluidsondersteuning je nodig hebt. Neem je schets op in de wiki.

![image](https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/fec1affe-004a-4a64-b4a7-b8d390b708ea)


## Breakdown schets

* Ik ga gebruik maken van `keyframes`, zodat ik de letters kan laten vallen en stuiteren.

![image](https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/7e5f06e0-fd4e-4456-8ea6-4768e0967088)


***

# 3. Bouwen

Dit is mijn `Keyframe drop animatie` stuiterend komt het uit de lucht vallen:

![Scherm­afbeelding 2023-12-07 om 21 18 49](https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/a63c754d-6170-4107-acdb-2644f3d9a2ca)




```

    @keyframes drop {
        0% {
            transform: translateY(-100vh);
            animation-timing-function: ease-in; 
        }
        40% {
            transform: translateY(-30vh);
            animation-timing-function: ease-in; 
        }
        65% {
            transform: translateY(-20vh);
            animation-timing-function: ease-in; 
        }
        82% {
            transform: translateY(-10vh);
            animation-timing-function: ease-in; 
        }
        92% {
            transform: translateY(-5vh);
            animation-timing-function: ease-in; 
        }
        25%, 55%, 75%, 87%, 97%, 100% {
            transform: translateY(0);
            animation-timing-function: ease-out; 
        }
```


***


# 4. Integreren 

* Live gezet in Vercel:

<img width="1469" alt="Scherm­afbeelding 2023-12-07 om 21 17 29" src="https://github.com/JalalToufik/back-to-static-creative-coding/assets/112856590/990f030e-4e24-4c20-9510-0967148723f8">


***


# 5. Presenteren 

* Tijdens de code-review ben ik mijn werk gaan presenteren voor eerste jaars studenten. Hier heb ik feedback ontvangen voor mijn interactie die ik heb toegepast op basis van de "Concept Roulette".

**Feedback:**

* Letters mogen wel meer letterlijk neervallen.
* De text lijkt nog te vrolijk en mogen nog wel meer effect hebben dat ze kapot gaan.
* Video kwaliteit is te laag
* Lijkt te veel op een oude powerpoint presentatie.





