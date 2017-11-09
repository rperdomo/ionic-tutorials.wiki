create the mock class, and then tell our providers array to
use that class (all of this inside the app.module.ts file
Don’t forget to remove it before deploying your app :P

    import { Camera } from '@ionic-native/camera';

    class CameraMock extends Camera {
        getPicture(options){
            return new Promise( (resolve, reject) => {
                resolve(`TWFuIGlzIGRpc3Rpbmd1aXNoZWQsIG5vdCBvbmx5IGJ5IGhpcyByZWFzb24sIG
                J1dCBieSB0aGlzIHNpbmd1bGFyIHBhc3Npb24gZnJvbSBvdGhlciBhbmltYWxzLCB3a
                GljaCBpcyBhIGx1c3Qgb2YgdGhlIG1pbmQsIHRoYXQgYnkgYSBwZXJzZXZlcmFuY2Ug
                b2YgZGVsaWdodCBpbiB0aGUgY29udGludWVkIGFuZCBpbmRlZmF0aWdhYmxlIGdlbmV
                yYXRpb24gb2Yga25vd2xlZGdlLCBleGNlZWRzIHRoZSBzaG9ydCB2ZWhlbWVuY2Ugb2
                YgYW55IGNhcm5hbCBwbGVhc3VyZS4=`);
            });
        }
    }
    @NgModule({
        declarations: [...],
        imports: [...],
        bootstrap: [IonicApp],
        entryComponents: [...],
        providers: [
        ...,
        {provide: Camera, useClass: CameraMock},
        ...
        ]
    })
    export class AppModule {}
