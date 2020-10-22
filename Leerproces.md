Welcome to the functional-programming wiki!

# Wat heb ik gedaan?

### 19-10-2020 FP
Ik heb om informatie gevraagd over de tech track en wat ik kan doen om mijn Javascript weer op te frissen voor de komende lessen. 
ik heb de opdrachten gemaakt van https://www.freecodecamp.org/learn over arrays voor het refreshen van mijn skills.

Vervolgens heb ik nog een snelle kijkje genomen naar de dataset van de betaalmethodes van parkeerplaatsen en heb eruit gehaald dat een groot gedeelte 45% ongeveer met een maestro kaart betaalt.


***
### 20-10-2020 FP

Werken aan de laastste stukjes van [Freecamp code](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-data-structures/iterate-through-all-an-arrays-items-using-for-loops) arrays. Deze heb ik vandaag afgerond en heb vervolgens een extra page aangemaakt in de wiki met daarin de verschillende stukjes codes die ik heb gebruikt in de opdrachten zodat ik ze makkelijk terug kan vinden en kan recyclen voor toekomstige opdrachten of om te kijken wat ze precies doen. 



### 21-10-2020 FP

Vandaag werk ik aan het opschonen van de data van de vragenlijst die is ingevuld. In de les werd het een en ander uitgelegd over hoe je makkelijk data kan opschonen. Ik heb een aantal voorbeelen gekopieerd om zelf uit te proberen. 

de map functie gebruiken voor het scannen van een array.

```
{
SurveyAnswers.map(answer => answer[kolomnaam])
}
```


Tijdens het koppelen van mijn javascript ben ik erachter gekomen dat er een bug zit in Atom, Sjors en guus hebben mij beide geholpen met het koppelen van mijn javascript zodat ik verder kon werken met het opschonen  van de data.

Voor mijn eigen test heb ik het stukje code hierboven gebruikt om de schoenmaat te weten van alle studenten

```
{
console.log("script loaded")
let kolomnaam = "schoenmaat"
const SurveyAnswers = data;




const specialeantwoorden = SurveyAnswers.map(answer => answer[kolomnaam])
console.log(specialeantwoorden)
}
```

Voor het testen van het opschonen van data heb ik eerst mijn naam gebruikt als test, ik probeer nu te kijken of hij herkent dat er een a in mijn naam zit, dit laat ik vervolgens in de console log zien. Maar tijdens het testen zag ik dat hij alleen mijn naam liet zien.
```
{

let naam = "anthony"
naam.includes('a')
console.log(naam)

}
```
## Een stap tegelijk

Tijdens het testen van mijn code ben ik erachter gekomen dat .map functie (higher order functie) gelijk een array voor je aanmaakt na het scannen van een array ik had ontzettend veel verwarring waarom de functie niet uppercase terug stuurde naar mijn variabele.
```
{
let uppercase = specialeantwoorden.map(function (schoonedata, index, all) {

  let test 
  schoonedata.toUpperCase(test)
  schoonedata.trim(test)
  return test

}
```

### 22-10-2020

Vandaag heb ik een idee om automerken op te schonen door eerst alle auto merken in hoofdletters te zetten en vervolgens alle stukjes string die niet te maken hebben met een merk eruit te knikkeren met de hulp van sjors heb ik een code gemaakt die door de array heen scanned voor de auto merken en vervolgens kijkt of die automerken overeenkomen met een andere array waar de hard coded automerken in staan. zoja dan returned hij de waarde naar een nieuwe var.

```
{
function merkChecker(string){
  for (merk of automerken) {
    if (string.includes(merk))
    return merk
  }
}

const schonemerken = opschonen.map(entry => merkChecker(entry));
}
```
# Wat heb ik geleerd?
Ik heb geleerd hoe je arrays kan manipuleren door verschillende stukjes code te gebruiken die ik heb geschreven als cheat sheet in [Codes](https://github.com/tilltheant/functional-programming/wiki/Codes)

### Cheatsheet codes

```
{
Shift()
unshift()
pop()
push()

Splice()

}
```

# Welke Functional patterns heb ik toegepast?