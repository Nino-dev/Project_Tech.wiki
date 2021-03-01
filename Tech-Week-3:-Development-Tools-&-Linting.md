# Week 3: Development Tools & Linting

## Development Tools

### Color Theme

Het is mogelijk om voorgeschreven color themes te implementeren in een text editor. Je kunt een theme kiezen naar je eigen voorkeur om je coding experience te optimaliseren en fijner te maken voor jezelf. 

Daarnaast is het ook mogelijk om een color theme te customizen. Voor VS Code kun je dit doen op de manier hoe het beschreven staat in het onderstaande artikel. 

[VS Code Themes](https://code.visualstudio.com/docs/getstarted/themes)

Zelf gebruik ik momenteel nog Atom. Voor Atom is het ook mogelijk om color themes te installeren: 
[Atom Themes](https://atom.io/themes)

### Editor Settings

In Atom heb je core settings en editor settings. De core settings hebben te maken met de interface van de desktop app.
De editor settings hebben te maken met hoe tekst weergegeven wordt in de editor etc. Denk aan hoe groot de indentation is naar het klikken van de tab key. 

### Editor Extensions

In VS Code noemen ze het extensions, in Atom packages. De benaming maakt in principe niet echt uit want het komt op hetzelfde neer. Extensies moet je zien als handige hulpmiddelen die coderen makkelijker kunnen maken. Uiteraard niet zozeer de logica van het coderen makkelijker maken maar bijvoorbeeld de mogelijkheid geven om kleine commands te schrijven die na het klikken van de enter key een hele regel code weergeeft (als voorbeeld). 

### CLI

CLI staat voor Command Line Interface. Dit is dus eigenlijk je terminal. In de terminal kun je commando's writen die handelingen uitvoeren. 
Vaak gebruikte commando's kunnen worden afgekort met een alias:

```
% alias uc=uncompress
% ls
hanoi.Z
% uc hanoi
% ls
hanoi
```

## Linting & formatting

Met linters kun je errors detecteren in je code. Dit kan uiteraard heel handig zijn omdat je direct een melding krijgt wanneer er bijvoorbeeld een fout in je syntax zit of wanneer iets undefined is. 

Met formatters kun je structuur geven aan je code. In je editor configuratie kun je bijvoorbeeld instellen hoeveel indentations er moeten komen na het klikken van de tab key. Hier heb je ook extensies voor. 

## Sass

Ik heb Sass geïnstalleerd en een build script gemaakt in mijn package.json waarin mijn .scss files gewatched worden en gecompiled worden naar mijn main.scss file. Daarnaast heb ik ook een folder/file structure aangemaakt voor mijn .scss files op een manier dat de styling makkelijk herbruikbaar en overzichtelijk is. 

### Bronnen

CMD. (z.d.-b). cmda-bt/pt-course-20-21. GitHub. Geraadpleegd op 1 maart 2021, van [https://github.com/cmda-bt/pt-course-20-21/blob/main/week-3.md](https://github.com/cmda-bt/pt-course-20-21/blob/main/week-3.md)

Sass. (z.d.). Sass: Sass Basics. Geraadpleegd op 1 maart 2021, van [https://sass-lang.com/guide](https://sass-lang.com/guide)

Orakzai, M. (z.d.). How to Add and Compile SCSS to Run Automatically in the Background on an existing Node.js project. Medium. Geraadpleegd op 1 maart 2021, van [https://mishkaorakzai.medium.com/how-to-add-and-compile-scss-to-run-automatically-in-the-background-on-an-existing-node-js-project-f0172141ae47](https://mishkaorakzai.medium.com/how-to-add-and-compile-scss-to-run-automatically-in-the-background-on-an-existing-node-js-project-f0172141ae47)




