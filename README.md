# Mood Camera Android

Prosta aplikacja Android MVP: przednia kamera + lokalna analiza twarzy przez Google ML Kit Face Detection. Aplikacja klasyfikuje ekspresję na podstawie prawdopodobieństwa uśmiechu:

- `Zadowolona / uśmiechnięta` — wysoki smile probability,
- `Neutralna mina` — środek zakresu,
- `Raczej niezadowolona / poważna mina` — bardzo niski smile probability.

Ważne: to nie jest prawdziwe czytanie humoru ani diagnoza emocji. To detekcja ekspresji twarzy z kamery.

## Jak zbudować APK

1. Otwórz katalog `MoodCameraAndroid` w Android Studio.
2. Poczekaj, aż Gradle pobierze zależności.
3. Wybierz: `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`.
4. Gotowy plik będzie tutaj:

```text
app/build/outputs/apk/debug/app-debug.apk
```

Alternatywnie z terminala:

```bash
gradle wrapper --gradle-version 8.9
./gradlew assembleDebug
```

## Uprawnienia

Aplikacja potrzebuje tylko uprawnienia:

```text
android.permission.CAMERA
```

## Prywatność

Analiza działa lokalnie na telefonie. Kod nie wysyła obrazu ani wyników do serwera.
