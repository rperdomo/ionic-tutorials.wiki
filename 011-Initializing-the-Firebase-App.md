src/app/app.component.ts file

    import firebase from 'firebase';

After that, you will go into the constructor and add this code snippet:

    firebase.initializeApp({
        apiKey: "",
        authDomain: "",
        databaseURL: "",
        storageBucket: "",
        messagingSenderId: ""
    });
