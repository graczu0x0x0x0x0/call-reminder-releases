# Przypominacz – nieodebrane połączenia

Aplikacja na Androida (8.0+, testowana na Motoroli G86 z Androidem 16), instalowana z APK.
Pilnuje nieodebranych połączeń na wybranych kartach SIM: pokazuje kolorowy alert na pełnym
ekranie z dźwiękiem, wibracjami i miganiem i przypomina co N minut, dopóki alertu świadomie
nie odrzucisz. Jeśli nie zareagujesz, wysyła SMS na drugi telefon. Na życzenie tak samo alarmuje
o przychodzących SMS-ach i MMS-ach (☰ → Ustawienia → *Wiadomości przychodzące*, domyślnie wyłączone).

Po otwarciu aplikacji widać **rejestr połączeń przychodzących na pilnowane karty** (a przy włączonym
alarmowaniu o wiadomościach także SMS-ów i MMS-ów, bez treści): kto dzwonił lub pisał (nazwa
i zdjęcie z kontaktów), kiedy, na którą kartę i czy połączenie odebrano. Rejestr można przeszukiwać po
nazwie (bez polskich znaków też działa) i po fragmencie numeru oraz zawęzić do nieodebranych albo wiadomości. Dotknięcie
wiersza pokazuje szczegóły i akcje, słuchawka otwiera numer w aplikacji Telefon. Ustawienia, nieobecność,
uprawnienia, dziennik i diagnostyka są w menu pod ikoną ☰ w prawym górnym rogu.

Na urlop, L4 lub wyjście bez telefonu jest **Nieobecność** (menu ☰): 2 godziny, do końca dnia,
1 dzień albo dowolny przedział od–do. W tym czasie nie ma alertów, przypomnień ani SMS-a, trwający
alert zostaje zamknięty, a po powrocie przychodzi ciche podsumowanie nieodebranych z tego okresu.

To repozytorium zawiera wyłącznie gotowe pliki APK. Aplikacja sama sprawdza tu dostępność nowych wersji.

## Instalacja

Gotowy APK każdej wersji jest w **[Wydaniach](https://github.com/graczu0x0x0x0x0/call-reminder-releases/releases/latest)**
(plik `przypominacz-X.Y.apk`, w opisie suma SHA-256). Ręcznie instaluje się go tylko za pierwszym razem –
kolejne wersje aplikacja pobiera i instaluje sama (sekcja „Aktualizacja z aplikacji”).

### Pierwsza instalacja

1. Pobierz APK z [Wydań](https://github.com/graczu0x0x0x0x0/call-reminder-releases/releases/latest) bezpośrednio
   na telefonie albo przenieś plik z komputera (kabel w trybie
   „Przesyłanie plików”, Dysk Google, e-mail…).
2. Otwórz plik w aplikacji *Pliki* na telefonie. Za pierwszym razem Android poprosi o zgodę
   „Instaluj nieznane aplikacje” dla tej aplikacji – zezwól i wróć.
3. **Zainstaluj** (lub **Aktualizuj**, gdy aplikacja już jest). Jeśli Play Protect ostrzeże przed
   nieznaną aplikacją, wybierz *Więcej szczegółów → Zainstaluj mimo to* (aplikacja nie jest w Sklepie Play).

### Aktualizacja z aplikacji

Raz dziennie aplikacja sprawdza wydania na GitHubie. O nowej wersji mówi ciche powiadomienie i baner na ekranie
głównym; ☰ → **Aktualizacja aplikacji** → **Pobierz i zainstaluj**. Za pierwszym razem Android poprosi o zgodę na
instalowanie aplikacji przez Przypominacza. Nic nie instaluje się bez potwierdzenia.
Po aktualizacji aplikacja się zamyka, a ciche powiadomienie potwierdza nową wersję.

### Po instalacji

Aktualizacja nie wymaga ponownej konfiguracji: uprawnienia, ustawienia i alarmy zostają, a niepotwierdzona
seria wraca sama. Mimo to po każdej aktualizacji otwórz aplikację, sprawdź **Działa** i użyj **Testuj alert** (☰ → Ustawienia).

Do diagnostyki służy **Dziennik zdarzeń** w aplikacji (☰ → Dziennik, „Udostępnij jako plik”).

### Pierwsza konfiguracja

1. Otwórz aplikację → menu **☰** → **Uprawnienia i ustawienia systemu** i doprowadź wszystkie pozycje do „✓ włączone”:
   rejestr połączeń, stan telefonu, powiadomienia, powiadomienia pełnoekranowe, wyświetlanie nad innymi
   aplikacjami, bez optymalizacji baterii (Motorola: *Bateria → Bez ograniczeń*), wyłączone
   „Wstrzymaj aktywność w nieużywanej aplikacji”, opcjonalnie kontakty.
2. Sprawdź, czy **głośność alarmu** w telefonie nie jest na zero (dźwięk alertu idzie strumieniem alarmu).
3. Menu **☰** → **Ustawienia** → zaznacz karty SIM, ustaw dźwięk, wibracje, kolor, godziny ciszy, ewentualnie SMS.
4. Ekran główny ma pokazywać zielony pasek **Działa** z nazwą karty. Użyj **Testuj alert** (w Ustawieniach).

### Alert o SMS-ach i MMS-ach

1. ☰ → **Ustawienia** → **Alarmuj o SMS-ach i MMS-ach** i zgoda na SMS-y. Gdyby Android odmówił jej aplikacji
   zainstalowanej z pliku: *Informacje o aplikacji → ⋮ → Zezwól na ustawienia z ograniczeniami*.
2. W aplikacji *Wiadomości* Google: zdjęcie profilowe → *Ustawienia wiadomości → Czaty RCS* → wyłącz RCS
   na pilnowanej karcie. Wtedy nadawcy wyślą zwykły SMS/MMS.
3. Wyślij próbny SMS z innego telefonu.

## Uprawnienia

| Uprawnienie / ustawienie | Po co |
|---|---|
| Rejestr połączeń (`READ_CALL_LOG`) | odczyt nieodebranych połączeń i konta (karty), na które przyszły |
| Stan telefonu (`READ_PHONE_STATE`) | lista kart SIM, koniec dzwonienia, wykrycie trwającej rozmowy |
| Kontakty (`READ_CONTACTS`, opcjonalne) | nazwy i zdjęcia dzwoniących w rejestrze na ekranie głównym; nazwa na ekranie alertu |
| Powiadomienia (`POST_NOTIFICATIONS`) | alert i przypomnienia na pasku, powiadomienie o problemach |
| Dokładne alarmy (`USE_EXACT_ALARM`, na Androidzie 12 `SCHEDULE_EXACT_ALARM`) | przypomnienia i SMS dokładnie o czasie, także w trybie uśpienia |
| Powiadomienia pełnoekranowe (`USE_FULL_SCREEN_INTENT`) | ekran alertu na zablokowanym telefonie |
| Wyświetlanie nad innymi aplikacjami (`SYSTEM_ALERT_WINDOW`) | pełny ekran alertu także na odblokowanym telefonie |
| Usługa pierwszego planu (`FOREGROUND_SERVICE`, `…_SYSTEM_EXEMPTED`) | odtwarzanie dźwięku i wibracji w tle |
| `WAKE_LOCK`, `VIBRATE` | telefon nie zasypia w trakcie alertu; wibracje |
| `RECEIVE_BOOT_COMPLETED` | odtworzenie alarmów i niepotwierdzonej serii po restarcie |
| Bez optymalizacji baterii (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) | system nie wstrzymuje aplikacji w tle |
| Wstrzymywanie nieużywanej aplikacji – wyłączone | aplikacja otwierana rzadko nie traci uprawnień |
| Odbieranie SMS-ów i MMS-ów (`RECEIVE_SMS`, `RECEIVE_MMS`) | alert o przychodzących wiadomościach; prośba dopiero przy włączeniu tej opcji. Bez `READ_SMS`: aplikacja nie ma dostępu do zapisanych wiadomości, zapamiętuje tylko nadawcę, godzinę i kartę |
| Wysyłanie SMS (`SEND_SMS`) | powiadomienie drugiego telefonu; prośba dopiero przy włączeniu opcji SMS |
| Internet (`INTERNET`, `ACCESS_NETWORK_STATE`) | wyłącznie sprawdzanie i pobieranie nowych wersji z GitHuba |
| Instalowanie aplikacji (`REQUEST_INSTALL_PACKAGES`) | przekazanie pobranej aktualizacji do instalatora systemu; zgoda dopiero przy pierwszej aktualizacji |

Aplikacja łączy się **tylko z GitHubem i tylko po aktualizacje**; nie wysyła żadnych danych z telefonu i nie ma
analityki. Codzienne sprawdzanie można wyłączyć (☰ → *Aktualizacja aplikacji*). Kopia zapasowa i przenoszenie danych
na inne urządzenie są wyłączone, bo dziennik zawiera numery telefonów.

## Znane ograniczenia

- **Czaty RCS** (wiadomości „z dymkiem” w Wiadomościach Google) nie są SMS-ami i Android nie informuje o nich
  innych aplikacji – alertu nie będzie. Dlatego RCS na pilnowanej karcie trzeba wyłączyć.
- Wiadomość, która przyszła przy zatrzymanej siłą aplikacji albo wyłączonej opcji, nie zostanie zgłoszona
  później (połączenia – tak, bo są w rejestrze).
- Android 17 przekazuje innym aplikacjom SMS-y z kodami jednorazowymi z kilkugodzinnym opóźnieniem.
  Zwykłych wiadomości to nie dotyczy.
- Przeczytanie wiadomości lub odpisanie nie zamyka alertu – trzeba go odrzucić.
- W rejestrze na ekranie głównym są tylko wiadomości odebrane przy włączonym alarmowaniu o nich (ostatnie 500).
  Usunięcie SMS-a w aplikacji Wiadomości nie usuwa wpisu z rejestru.
- Po restarcie telefonu aplikacja działa dopiero **po pierwszym odblokowaniu** (rejestr połączeń
  i dane aplikacji są w pamięci szyfrowanej do odblokowania). Nieodebrane z tego okresu zostaną
  zgłoszone zaraz po odblokowaniu.
- „Wymuś zatrzymanie” w ustawieniach systemu kasuje alarmy aplikacji – do czasu jej otwarcia nic nie działa.
- Bez uprawnienia „wyświetlanie nad innymi aplikacjami” na **odblokowanym** telefonie pojawi się tylko
  powiadomienie u góry ekranu zamiast pełnego ekranu.
- W trakcie niepotwierdzonej serii system pokazuje ikonę budzika i „następny alarm” (cena niezawodnego
  budzenia z trybu uśpienia, `setAlarmClock`).
- Wykrywane są połączenia komórkowe zapisywane w rejestrze; komunikatory (WhatsApp itp.) – nie.
  Rozmowa w komunikatorze jest jednak rozpoznawana jako „trwa rozmowa” (tryb audio).
- Gdy nie da się dopasować wpisu do karty (nietypowy `PHONE_ACCOUNT_ID`), alert i tak
  się pojawia z kartą „nieznana karta” – ekran **Diagnostyka** pokazuje, co zapisał telefon.
- Jeśli telefon zapisuje odrzucone połączenia jako „nieodebrane” (u części producentów), będą
  wywoływać alert. Motorola używa aplikacji Telefon Google, która zapisuje je jako „odrzucone” –
  sprawdź w **Diagnostyce** (kolumna `TYPE`: 3 = nieodebrane, 5 = odrzucone).
- Gdy w ustawieniach „Nie przeszkadzać” wyłączysz alarmy, dźwięk alertu też zostanie wyciszony.
- Ekran alertu miga 1 raz na sekundę (bezpieczny limit dla osób z padaczką fotogenną).
- Limit 10 SMS-ów na dobę liczy też testowe SMS-y i ponowienia.

## Licencja

[MIT](LICENSE)
