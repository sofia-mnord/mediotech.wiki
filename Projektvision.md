# Projektvision

## Bakgrund och problembeskrivning
I dagens samhälle är digitalisering en självklar del av den moderna sjukvården. Med långa vårdköer och en åldrande befolkning är det viktigt att patienter kan genomföra sin vård på ett så smidigt sätt som möjligt. På många kliniker och mottagningar genomförs undersökningar i hemmet, exempelvis sömnapnéutredning eller långtids-EKG.

Patienten får instruktion av vårdpersonal hur utrustningen ska användas, och lånar sedan hem den enligt överenskommelse. För att effektivisera flödet och säkerställa att utrustningen återlämnas i tid, är det viktigt att dokumentera utlån och inlämningar på ett smidigt sätt.

Detta projekt syftar till att utveckla ett digitalt system för utlåning av medicinteknisk utrustning, liknande hur utlåning av böcker och media fungerar på bibliotek. Systemet ska skapa en mer strukturerad process för vårdpersonal och samtidigt ge patienten kvittenser för utlåning och inlämning.

## Användar/mål-grupper/Intressenter
Vårdpersonal på medicinska mottagningar och kliniker som administrerar utlåning och inlämning av medicinteknisk utrustning.

Patienter som lånar medicinteknisk utrustning, vilket innefattar personer i alla åldrar.

## Marknad
Kliniker saknar ett strukturerat digitalt system för hantering av utlåning av medicinteknisk utrustning och ett digitalt utlåningssystem kan minimera risken för felaktig hantering och förbättra återkopplingen till patienter.Det finns liknande system för utlåning på bibliotek, men dessa är inte anpassade för medicinteknisk utrustning.

## Baskrav/Egenskaper/Features/Unique Selling Points
* Inloggning för personal
* Registrering av utlåningRegistrering av inlämning
* Historik och överblick
* Bekräftelse till patienter via sms eller mail

## Teknik
* Frontend: JavaScript, HTML, CSS
* Backend: Firebase (Firestore för datalagring och Firebase Authentication för inloggning)