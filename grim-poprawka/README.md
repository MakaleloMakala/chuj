# Poprawka GrimAC 2.3.75 (bc0b51b): bariery w menu sprzedaży ExcellentShop

## Przyczyna

Grim **nie zmienia bajtów** pakietów ekwipunku. Za chwilę po ich wysłaniu **ponownie wysyła cały ekwipunek**
(`Player#updateInventory()`), a to kasuje bariery.

1. ExcellentShop (`PacketEventsSellingMenuAdapter`) po otwarciu menu (`onReady` → `triggerSlotUpdates`)
   wysyła dla każdego slotu gracza pakiet `SET_PLAYER_INVENTORY`. Jego listener podmienia w nim item
   na BARRIER (albo dodaje lore z ceną). W `WINDOW_ITEMS` sklep zmienia tylko sloty górnej części menu
   (`isProductSlot`), dolnej części (ekwipunku gracza) już nie.
2. Grim odczytuje ten pakiet już po zmianie i zapisuje w swojej kopii ekwipunku
   (`CompensatedInventory` → `CorrectingPlayerInventoryStorage.setItem`), że w slocie jest BARRIER.
   `setItem` planuje kontrolę tego slotu za 5 ticków (`pendingFinalizedSlot`).
3. `CorrectingPlayerInventoryStorage.tickWithBukkit()` → `checkThatBukkitIsSynced()` porównuje typ i ilość
   z prawdziwym ekwipunkiem Bukkita: BARRIER ≠ DIAMOND, więc uznaje to za desync, wywołuje
   `player.platformPlayer.updateInventory()` i zapisuje u siebie prawdziwy item.
4. Serwer wysyła `WINDOW_ITEMS` z prawdziwymi itemami. Sklep nie przerabia w nim dolnej części okna,
   więc po około 250 ms gracz widzi prawdziwe przedmioty. Dodatkowo co 5 ticków Grim sprawdza
   kolejny slot (siatka bezpieczeństwa), więc bariery wróciłyby i znikały ponownie przy każdym kliknięciu.

Dlaczego pomaga tylko `grim.exempt`: tylko ono usuwa obiekt `GrimPlayer`, a z nim tick ekwipunku.
`grim.nomodifypacket` dotyczy tylko pakietów, które Grim przepisuje (velocity, teleport, metadata…),
`grim.disabled` wyłącza alerty i checki, a kompensacja ekwipunku działa dalej.
`disable-default-resync-handler` dotyczy resynchronizacji bloków, nie ekwipunku.

### Co sprawdziłem i co NIE jest przyczyną
- **Ustawienia wbudowanego PacketEvents** (`PacketEventsInit`): `reEncodeByDefault(false)`, `preViaInjection(true)`.
  W PacketEvents 2.x (`EventContainer`) wrapper jest odrzucany, jeśli nikt nie wywołał `markForReEncode(true)`,
  i do sieci idą oryginalne bajty. Grim nie oznacza pakietów ekwipunku do przepakowania, więc ich nie nadpisuje.
- **Kolejność handlerów Netty**: każda kopia PacketEvents wstawia swój encoder przed `encoder`. Grim czyta pakiet
  już po zmianie przez sklep (dlatego widzi BARRIER). To samo w sobie jest poprawne, bo tak wygląda on u klienta.
- **Listenery Grima na WINDOW_ITEMS / SET_SLOT / SET_PLAYER_INVENTORY** (`CompensatedInventory`,
  `PacketEntityReplication`): tylko odczytują dane, nie anulują pakietów i nie zmieniają ich.
  `SET_CURSOR_ITEM` w ogóle nie jest obsługiwany.
- **Inne miejsca, gdzie Grim wysyła ekwipunek**: `needResend` (po niewspieranym typie okna),
  `SET_SLOT` z ręką po anulowanym stawianiu bloku (`CheckManagerListener`). W menu sprzedaży żadne z nich nie działa.
- **config.yml**: żadna istniejąca opcja nie wyłącza `checkThatBukkitIsSynced`, więc potrzebna jest zmiana w kodzie.

## Poprawka
Grim zapamiętuje sloty, których obecna wartość pochodzi z pakietu wysłanego przez serwer
(`WINDOW_ITEMS`, `SET_SLOT`, `SET_PLAYER_INVENTORY`), jeśli od tego czasu klient niczego w nich nie zmienił.
Klient pokazuje w takim slocie dokładnie to, co było w pakiecie, więc różnica względem Bukkita oznacza,
że pakiet zmienił inny plugin. Dla takich slotów Grim **nie wywołuje `updateInventory()`**.
Gdy klient sam zmieni slot (kliknięcie, postawienie bloku itd.), oznaczenie znika
i resync działa jak dotąd, więc prawdziwe desynchronizacje dalej są naprawiane.
Grim nadal odczytuje wszystkie pakiety, a checki działają bez zmian.

Opcja w `config.yml` (domyślnie `true`, a gdy jej brak, też działa jak `true`):
```yaml
respect-plugin-inventory-packets: true
```
`false` przywraca oryginalne zachowanie. Po zmianie wpisz `/grim reload`.

### Zmienione pliki
- `common/src/main/java/ac/grim/grimac/utils/lists/CorrectingPlayerInventoryStorage.java`: śledzenie slotów + pominięcie resyncu
- `common/src/main/java/ac/grim/grimac/utils/inventory/InventoryStorage.java`: pusta metoda `markSetByServerPacket`
- `common/src/main/java/ac/grim/grimac/utils/inventory/slot/Slot.java`: `setFromServerPacket`
- `common/src/main/java/ac/grim/grimac/utils/latency/CompensatedInventory.java`: oznaczanie slotów w handlerach pakietów
- `common/src/main/java/ac/grim/grimac/player/GrimPlayer.java`: odczyt opcji
- `common/src/main/resources/config/en.yml`, `pl.yml`: nowa opcja z komentarzem

### Nanoszenie na nowsze wersje
```bash
git clone https://github.com/GrimAnticheat/Grim.git && cd Grim
git checkout <nowa wersja>
git apply --3way /sciezka/grim-respect-plugin-inventory-packets.patch
```
Budowanie (wymaga JDK 25): `./gradlew :bukkit:build -x test` → `bukkit/build/libs/grimac-bukkit-*.jar`.
Jeśli nie masz dostępu do maven.fabricmc.net, zakomentuj lokalnie linie `include("fabric…")` w `settings.gradle.kts`
(do jara dla Paper moduł Fabric nie jest potrzebny).
