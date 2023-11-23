# Conventies

Ik werk aan de hand van 5 gekozen code conventions uit [deze bron](https://google.github.io/styleguide/htmlcssguide.html). Daarnaast gebruik ik standaard een indentation van één tab.

## 3.1.4 Multimedia Fallback:

"For images that means use of meaningful alternative text (alt) and for video and audio transcripts and captions, if available."

![Schermafbeelding 2023-10-09 104836](https://github.com/Annevd/the-client-website/assets/144004647/d582627b-e5f8-43af-8e2a-9901ba980ff8)

## 3.2.1 General Formatting:

"Use a new line for every block, list, or table element, and indent every such child element."

![Schermafbeelding 2023-10-09 105127](https://github.com/Annevd/the-client-website/assets/144004647/e1cf6feb-094d-48dc-b33f-5aaa506b8a51)

## 3.2.3 HTML Quotation Marks:

"When quoting attributes values, use double quotation marks."

![Schermafbeelding 2023-10-09 104836](https://github.com/Annevd/the-client-website/assets/144004647/7e1fabf7-e897-4fba-8a07-c46a112952f7)

## 4.1.10 Leading 0's:

"Put 0s in front of values or lengths between -1 and 1."

![Schermafbeelding 2023-10-09 105525](https://github.com/Annevd/the-client-website/assets/144004647/37f1e9f2-cfe5-40e2-9de3-0c04aa4b2cc7)

## 4.2.6 Selector and Declaration Separation:

"Always start a new line for each selector and declaration."

![Schermafbeelding 2023-10-09 105725](https://github.com/Annevd/the-client-website/assets/144004647/0fa36650-7aef-487c-83e9-4e149caf994d)

# Process

### 📆 20 november 2023

Vandaag ben ik begonnen met het alvast opzetten van een aantal buttons. Omdat ik geen tijd had om vandaag al mijn code te herschrijven heb ik deze voor nu gemaakt in codepen.

**Opzet voor sorteer menu:**
```HTML
<form>
   <label class="sort" for="sort">Sorteer op</label>
   <select name="sort" id="sort">
    <option value="volvo">Populariteit</option>
    <option value="saab">Nieuwste tot oudste</option>
    <option value="opel">Oudste tot nieuwste</option>
    <option value="audi">Meest recent</option>
  </select>
</form>
```
```CSS
form {
  display: flex;
  align-items: center;
}

form select {
  padding: 0.5rem 0.75rem;
  border-radius: 0.75rem;
  border: none;
  outline: 0;
  font-family: AvenirMedium 'sans serif';
  font-size: 1rem;
}

form label {
  margin-right: 1rem;
  font-family:  Verdana, Arial, Helvetica, sans-serif;
}
```

**Opzet voor leeslijst knop:**

```HTML
<div class="container">
<button>
  <i class='bx bx-plus'></i>
  <p>Leeslijst</p>
  <p>(3)</p>
</button>
<div>
```
```CSS
.container {
  max-width: 8rem;
}

button {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.25rem 0.5rem;
  width: 100%;
  border-radius: 0.75rem;
  border: none;
  background-color: black;
}

button i {
  font-size: 1.5rem;
  color: white;
}

p {
  color: white
}
```

**Opzet voor overige knoppen:**

```HTML
<button>
  <i class='bx bxs-trash' ></i>
</button>
```
```CSS
button {
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 1rem;
  border-radius: 0.75rem;
  border: none;
  background-color: white;
  padding: 0.5rem;
}

i {
  font-size: 1.5rem;
  color: red;
}
```
### 📆 21 november 2023

Vandaag heb ik mij bezig gehouden met het herschrijven en verbeteren van mijn code. Ik heb mij dit keer vooral gefocust op de CSS omdat er heel veel dingen dubbel stonden of onnodig waren. Ook heb ik class-names verbeterd en hopelijk duidelijker gemaakt. Waar mogelijk heb ik ook divs veranderd in een meer semantisch element zoals een ```<section>```. Daarnaast heb ik de buttons die ik gister gemaakt heb (zie hierboven) op o.a. de nieuwe pagina 'Leeslijst' en de originele pagina verwerkt.

Tot slot heb ik aan de hand van onze Living Styleguide nog een font fallback toegevoegd zoals geleerd in de les Koop van maandag 20 november: 
```CSS 
font-family: AvenirMedium, Arial;
```

### 📆 22 november 2023

Om de leeslijst en de uitleengeschiedenis visueel van elkaar te scheiden heb ik andere boeken en boekcovers toegevoegd aan de leeslijst pagina.

### 📆 23 november 2023

Ik heb op verzoek van de opdrachtgever het stukje van de aanbevolen activiteiten veranderd. In plaats van 6 losse activiteiten, is er nu één uitgelicht. Achter deze activiteit staan nog 2 geblurde activiteiten om duidelijk te maken dat er nog meer zijn (zie ook 'meer' knop).

Op een klein scherm heb ik dit gedaan door een grid te maken met 8 columns ```(grid-template-columns: repeat(8, 1fr);``` om het mogelijk te maken de foto's onder elkaar te overlappen. Op grotere schermen maak ik gebruik van media-queries om het aantal grid-columns te verhogen om meer controle over de grootte van de foto's te krijgen. De hoogte van de uitgelichte foto is 100% en de twee foto's erachter 80%.

Ook heb ik een simpele pagination gemaakt:
```HTML
<div class="page-container">
    <ul>
        <li>Vorige</li>
        <li>1</li>
        <li>2</li>
        <li>3</li>
        <li>4</li>
        <li>Volgende</li>
    </ul>
</div>
```

```CSS
.page-container{
    display:flex;
    justify-content: center;
    margin-bottom: 2rem;
}

.page-container ul {
    display: flex;
    list-style-type: none;
}

.page-container li {
    margin: 0.5rem;
    padding: 0.25rem 0.75rem;
    border-radius: var(--border-radius);
}

.page-container li:nth-of-type(2) {
    background: white;
}
```