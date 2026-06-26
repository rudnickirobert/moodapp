# Jak zbudować APK bez Android Studio — z telefonu przez GitHub Actions

Ten projekt ma gotowy workflow GitHub Actions: `.github/workflows/build-apk.yml`.
Po wrzuceniu projektu do repozytorium GitHub workflow zbuduje `app-debug.apk` w chmurze.

## Kroki z telefonu

1. Wejdź na GitHub w przeglądarce i utwórz nowe repozytorium, np. `MoodCameraAndroid`.
2. Wrzuć pliki projektu do repozytorium.
   - Najwygodniej z komputera, ale z telefonu też się da przez aplikację GitHub albo przeglądarkę w trybie desktop.
3. Otwórz zakładkę `Actions`.
4. Wybierz workflow `Build Android APK`.
5. Kliknij `Run workflow`.
6. Po zakończeniu wejdziesz w wykonanie workflow i na dole będzie `Artifacts`.
7. Pobierz artifact `mood-camera-debug-apk`.
8. W środku będzie `app-debug.apk`.

## Instalacja na Androidzie

1. Pobierz APK na telefon.
2. Otwórz plik.
3. Android może poprosić o zgodę na instalację aplikacji spoza Google Play.
4. Nadaj zgodę dla przeglądarki/menedżera plików.
5. Zainstaluj.

## Ważne

To jest debug APK, czyli wersja testowa. Telefon pokaże ostrzeżenia, bo aplikacja nie jest podpisana produkcyjnym certyfikatem Google Play.
