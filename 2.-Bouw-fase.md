- Bij Abovo werken wij in sprints van 2 weken, ik zal eerst beginnen met het leren kennen van de framework Angular die zij voornamelijk gebruiken bij elk project. Hierin zal ik ook de komende tijd mee bezig zijn.

## Angular Tutorial

* Mijn eerste opdracht is het volgen van de basis Angular tutorial. Hier ben ik de stappen gaan volgen bij het installeren en het opzetten van een Angular omgeving. Dit is wat ik ga leren met deze [tutorial](https://www.youtube.com/watch?v=xAT0lHYhHMY&list=TLPQMDUwMjIwMjR5499RQNlL8A&index=2&ab_channel=Angular): 

1. Het ontwikkelen van een applicatie met Angular CLI.
2. Het bouwen van componenten en routes in TS.
3. Het gebruiken van services en het maken van een HTTP-requests.

### 1. Installatie framework - Angular

* Ik ben begonnen met het installeren door deze command in te voeren `npx install -g @angular/cli` vervolgens folder aanmaken `cd my-app` en dan `npm install`.

![image](https://github.com/JalalToufik/Angular-app/assets/112856590/002dbbc4-873a-46bd-963e-184a52f1b7c6)



### 2. Bouwen van component

* Na de installatie ben ik mijn eerste component gaan maken in TypeScript. Dit ging net iets anders dan ik gewend ben. Dit kan door in de terminal deze command in te voeren `npx ng generate component Home --standalone --inline-template`. 

```
import {Component} from '@angular/core';

@Component({
  selector: 'app-home',
  standalone: true,
  imports: [],
  template: `
    <h1>Home</h1>
  `,
  styleUrls: ['./app.component.css'],
})
export class AppComponent {
  title = 'Home';
}
```
### 2. Angular Routes maken

* In `app.routes` maken we een path aan waarbij we de HomeComponent exporteren.


![image](https://github.com/JalalToufik/Abovo/assets/112856590/b1b3000e-2878-4c90-831f-cb36b3383c7f)


```
export const routes: Routes = [    
    {
        path: '',
        component: HomeComponent, 
        title: 'Home Page',
    }
];
``` 

* Daarna importeren wij de route in `app.component.ts`, doormiddel `import { RouterOutlet } from '@angular/router';`
* Vervolgens voeg je hem bij imports toe `imports: [ HomeComponent, RouterOutlet],`
* Tenslotte maak je in de template `<router-outlet></router-outlet>` aan.

![image](https://github.com/JalalToufik/Abovo/assets/112856590/941fa639-4a67-4c71-903e-015e43a8bd7c)


### 3. Detail-page aanmaken

* Om een detail-page aan te maken, voor de de commando `npx  ng g c details --standalone --inline-template` in (NG = "Angular CLI" / G = "Generate" / C= "Component" / Details= "Naam" / Standalone= "Toont aan dat het een standAlone component is" / Inline-template= "Maakt een template property voor de component aan". Nu maakt hij zelf een mapje aan zoals hieronder: 

![image](https://github.com/JalalToufik/Abovo/assets/112856590/4cf0a932-2889-4ec1-8ec6-6b39b97a6f2b)

* Daarna maken we de route aan in `app.routes.ts`:

```
    {
        path: 'details',
        component: DetailsComponent,
        title: 'Details Page'
    }
```

* Nu moeten we het importen `RouterModule` in het component waar we de koppeling willen maken naar de detailpage. Met **RouterLink** kan ik een <a> attribuut gebruiken.

```
      <a routerLink="details">Learn more</a>
```
* Volgende stap is dat de geklikte link wel specifiek de gewenste detailpagina moet tonen. Dit doe je door in routeLink een ID te geven met `housingLocation`. 

```
       <a [routerLink]="['/details', housingLocation.id]">Learn more</a>
```

* In de map `Routes.ts` voegen we dit ook toe in de path: 

```
    {
        path: 'details/:id ',
        component: DetailsComponent,
        title: 'Details Page'
    }
```

* Nu moeten we Route parameters aanmaken, dit heb ik gedaan in de detail-component:

```
template: `<p>details works! {{ housingLocationId }}</p>`,
```
```
export class DetailsComponent {
         route: ActivatedRoute = inject(ActivatedRoute);
         housingLocationId = -1;
         constructor() {
             this.housingLocationId = Number(this.route.snapshot.params['id']);
         }
     }
```

![image](https://github.com/JalalToufik/Angular-app/assets/112856590/62a2ccdf-483e-47f9-9588-b02cc30edecf)

* Vervolgens willen we de data ophalen doormiddel `Inject` te gebruiken aangezien we de data in het mapje `Housing.service.ts` hebben opgeslagen. Dit zijn de voordelen ervan:

<img width="638" alt="Scherm­afbeelding 2024-02-07 om 13 15 44" src="https://github.com/JalalToufik/Angular-app/assets/112856590/bec1d676-3a2e-4a8b-9932-27350518364e">

`housingLocation.ts`

![image](https://github.com/JalalToufik/Angular-app/assets/112856590/9cb7c6ab-e59a-4019-8aac-a1e35c7a1b29)

`housing.service.s`

![image](https://github.com/JalalToufik/Angular-app/assets/112856590/d6fd01ee-446a-4bfe-bd94-590b21e36058)



* Tenslotte ben ik de article gaan opzetten en stylen en nu is de detailpage dynamisch!

```
      <img
        class="listing-photo"
        [src]="housingLocation?.photo"
        alt="Exterior photo of {{ housingLocation?.name }}"
        crossorigin
      />
      <section class="listing-description">
        <h2 class="listing-heading">{{ housingLocation?.name }}</h2>
        <p class="listing-location">{{ housingLocation?.city }}, {{ housingLocation?.state }}</p>
      </section>
      <section class="listing-features">
        <h2 class="section-heading">About this housing location</h2>
        <ul>
          <li>Units available: {{ housingLocation?.availableUnits }}</li>
          <li>Does this location have wifi: {{ housingLocation?.wifi }}</li>
          <li>Does this location have laundry: {{ housingLocation?.laundry }}</li>
        </ul>
```

![image](https://github.com/JalalToufik/Angular-app/assets/112856590/cad67402-1716-4f3b-aebf-526e68ecfcd8)

### 4. Bouwen van formulier 

* In de Detailpage bouw ik ook een formulier waarbij de gebruiker kan aanmelden, voor het gewenste huisje.

* Hiervoor bouw ik een `FormGroup` om de data te vertegenwoordigen die we willen verzamelen:

```
  applyForm = new FormGroup({
    firstName: new FormControl(''),   
    lastname: new FormControl(''),
    email: new FormControl('')
  }); 
```
* Volgende stap is connectie maken met de formulier en de FormGroup:

```
        <form [formGroup]="applyForm">

```
* Nu moet de `submit-button` werkend maken. Eerst moet ik toegang krijgen op de values van de `FormGroup` op te halen:

```
<form [formGroup]="applyForm" (submit)="submitApplication()">
-------------------------------------------------------------
  submitApplication(){
    this.housingService.submitApplication(
      this.applyForm.value.firstName ?? '',
      this.applyForm.value.lastName ?? '',
      this.applyForm.value.email ?? ''
    );
```

* Nu moet deze functie in de `housing.service.ts` aangemaakt worden.

```
  submitApplication(firstName: string, lastName: string, email: string) {
    console.log( firstName, lastName, email);
  }
``` 

<img width="362" alt="Scherm­afbeelding 2024-02-07 om 14 57 58" src="https://github.com/JalalToufik/Angular-app/assets/112856590/59196178-7fa5-49c5-b593-abc0a2b863aa">
<img width="423" alt="Scherm­afbeelding 2024-02-07 om 14 58 11" src="https://github.com/JalalToufik/Angular-app/assets/112856590/ef62706e-5c77-45bc-85ee-32da59a5ed55">

### 5. Opbouw van HTTP request 

* Eerst installeren we json-server met `npm install -g json-server`, daarna maken we een json-file aan waarin we de data verplaatsen `touch db.json` vervolgens na de data goed is overgezet kunnen we de url ophalen door `json-server --watch db.json `.

<img width="576" alt="Scherm­afbeelding 2024-02-07 om 16 21 53" src="https://github.com/JalalToufik/Angular-app/assets/112856590/f1bc23af-9570-4cc9-baab-3d40d0d33156">

* Wrapping de fetch-call in een service: 

```
  url = 'http://localhost:3000/locations'

  async getAllHousingLocations(): Promise<HousingLocation[]> {
    const data = await fetch(this.url); 
    return await data.json() ?? []; 
  }
```

* Nieuwe parameter in `home.component.ts`:

```
  constructor() {
    this.housingService.getAllHousingLocations().then((housingLocationList: HousingLocation[]) => {
      this.housingLocationList = housingLocationList;
    });
    
  }
```
* Ook nieuwe parameter in `detail.component.ts`:
```
  constructor() {
    const housingLocationId = Number(this.route.snapshot.params['id']);
    this.housingService.getHousingLocationById(housingLocationId).then(housingLocation => {
      this.housingLocation = housingLocation;
    });
  }
```
* Belangrijk is wel dat de JSON-server wel live staat met `json-server --watch db.json `


<img width="668" alt="Scherm­afbeelding 2024-02-08 om 09 51 52" src="https://github.com/JalalToufik/Angular-app/assets/112856590/c2a923d3-c01e-4703-8fa1-136a87aa026b">

### 6. Zoekbar werkend maken om te filteren 
 
* Eerst maak ik een variable aan in de template door `<input #filter>`.
* Daarna in de button voegen ik een click handler `<button (click)="filterResults(filter.value)"> ` ( Filter.value heeft toegang naar de HTML element. Door de click handler zetten we de textg value over naar de component class.)

* Nu moeten ik de housingLocationList veranderen aangezien dit de source of truth is in de app voor listing.
<img width="660" alt="Scherm­afbeelding 2024-02-08 om 10 27 39" src="https://github.com/JalalToufik/Angular-app/assets/112856590/b8be6e00-a6bd-442f-b2a7-ee9540114ffc">

* Daarna updaten ik de component-class:
<img width="428" alt="Scherm­afbeelding 2024-02-08 om 10 29 46" src="https://github.com/JalalToufik/Angular-app/assets/112856590/d1748e15-fcb4-4198-93c4-73b90335702d">

* In de `constructor` voeg ik een nieuw expression:
<img width="921" alt="Scherm­afbeelding 2024-02-08 om 10 32 04" src="https://github.com/JalalToufik/Angular-app/assets/112856590/f35bd3e0-a4b0-40af-af21-8bc861458175">

* Vervolgens maak ik een filterResults function:

1. Add code to check for blank text and receive all housing locations: 
`
  filterResults(text: string) {
    if (!text) this.filteredLocationList = this.housingLocationList;
  }
`

2. Nu maken een functie voor het echte filteren:

<img width="773" alt="Scherm­afbeelding 2024-02-08 om 10 54 37" src="https://github.com/JalalToufik/Angular-app/assets/112856590/c7c2a906-2002-43d4-a9e0-239e53757ef5">

3. Filter werkt nu op basis van het zoeken op "city:

<img width="536" alt="Scherm­afbeelding 2024-02-08 om 10 56 38" src="https://github.com/JalalToufik/Angular-app/assets/112856590/59a04d3d-43bd-4244-a1d7-b180c9dadb84">


