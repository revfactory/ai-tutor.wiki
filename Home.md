### Create App
```
$ ng new ai-tutor
```

### Run App
```
$ cd ai-tutor
$ ng serve
```

### tutorial
https://angular.dev/tutorials/learn-angular

### Install Tailwindcss CSS with Angular
https://tailwindcss.com/docs/guides/angular
```
$ npm install -D tailwindcss postcss autoprefixer
$ npx tailwindcss init
```

### Add Tutor list
```
$ ng g c tutor-list
```
#### app.routes.ts
```
export const routes: Routes = [
  { 
    path: '', 
    redirectTo: 'tutors', 
    pathMatch: 'full' 
  },
  { 
    path: 'tutors', 
    component: TutorListComponent 
  },
];
```


### Add Tutor Service
```
$ ng g s tutor
```

### Add Tutor Module with routing
```
$ ng g m tutor
```

