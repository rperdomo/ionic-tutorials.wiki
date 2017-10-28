$ ionic cordova plugin add cordova-plugin-camera --save  
$ npm install --save @ionic-native/camera

    //open app.module.ts file and import the plugin, then inject it:

    import { Camera } from '@ionic-native/camera';
    @NgModule({
        declarations: [...],
        imports: [...],
        bootstrap: [IonicApp],
        entryComponents: [...],
        providers: [
        ...,
        Camera,
        ...
        ]
    })
    export class AppModule {}