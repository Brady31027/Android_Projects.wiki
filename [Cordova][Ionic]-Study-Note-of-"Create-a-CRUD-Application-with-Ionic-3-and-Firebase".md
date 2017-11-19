## Agenda
* Lazy Loading
* Add Firebase Support
* Push Data to Firebase
* Query Data from Firebase
* Edit Data in Firebase
* Delete Data from Firebase
  
## Lazy Loading
* Using lazy loading is always a better option according to the best practice
* We will use bootstrapping home page as an example
  * Create home.module.ts under /src/app/pages/home/
  * Contents of home.module.ts
  ```typescript
    import { NgModule } from '@angular/core';
    import { IonicPageModule } from 'ionic-angular';
    import { HomePage } from './home';

    @NgModule({
      declarations: [HomePage],
      imports: [IonicPageModule.forChild(HomePage)],
    })
    export class HomeModule{}
  ```  
  * Edit existing home.ts
    * Import IonicPage from 'ionic-angular'
    ```typescript
      import { NavController, IonicPage } from 'ionic-angular';
    ```  
    * Add IonicPage decorator above the @Comonent decorator
    ```typescript
      @IonicPage()  
    ```  
  * Edit existing app.component.ts
    * Change rootPage to indicated string and remove the imported HomePage component
    ```typescript 
      - import { HomePage } from '../pages/home/home';
      export class MyApp {
         - rootPage:any = HomePage;
         + rootPage:string = 'HomePage';
    ```  
  * Edit existing app.module.ts
    * Remove HomePage from @NgModule decorator
    ```typescript
      @NgModule({
        declarations: [
          MyApp,
          -HomePage
        ],
        entryComponents: [
          MyApp,
          -HomePage
        ],
    ```  
## Add Firebase Support  
* Create a Firebase backend from (Firebase Official Site)[https://firebase.google.com/]  
  * Copy related Firebase config
  ```javascript
     var config = {
       apiKey: "YOU_API_KEY",
       authDomain: "YOUR_AUTH_DOMAIN",
       databaseURL: "YOUR_DB_URL",
       projectId: "YOUR_PROJ_ID",
       storageBucket: "",
       messagingSenderId: "YOUR_MSG_SENDER_ID"
     };
  ```  
* Create a firebase.credentials.ts under /app
  * Copy your firebase config into firebase.credentials.ts
  ```typescript
    export const FIREBASE_CONFIG = {
       apiKey: "YOU_API_KEY",
       authDomain: "YOUR_AUTH_DOMAIN",
       databaseURL: "YOUR_DB_URL",
       projectId: "YOUR_PROJ_ID",
       storageBucket: "",
       messagingSenderId: "YOUR_MSG_SENDER_ID"
    };
  ```    
* Install angular firebase packages
  * $sudo npm install -g firebase angularfire2 
    * Remember to install angular cli first
  
* Add Angular Firebase module to app.module.ts
  ```typescript
   
  ```
  
## Push Data to Firebase
## Query Data from Firebase
## Edit Data in Firebase
## Delete Data from Firebase

## Other References
* https://github.com/angular/angularfire2/blob/master/docs/ionic/v3.md 