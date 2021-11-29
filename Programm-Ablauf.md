# Programmablauf
1. Auf Sensor warten
2. Wenn Sensor auslöst: Funktion zum_wohl aufrufen

## Anforderungen/Überlegungen
* Programm-Autostart, wenn Raspberry Pi bootet
* Stromausfall-Handling? Möglichkeit einen Parameter zu speichern (läuft)?
* Zustandsanzeige?

### Funktion zum_wohl
```
function zum_wohl(){
    funktion_laeuft = true;
    if (funktion_laeuft == true){
        exit();
    }else{
        licht_an();
        koerper_aufrichten(); 
        anschauen(); 
        zum_fenster_schauen(); 
        glas_heben(); 
        glas_senken(); 
        go_to_startposition();
        wait_five_sec(); 
        funktion_laeuft = false;
    }
}

function go_to_startposition(){
    licht_aus(); 
    gerade_aus_schauen(); 
    koerper_senken(); 
}

```

