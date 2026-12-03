Cílem této kapitoly je vytvořit dva základní datové modely – klienta (Client) a kalendářovou událost (CalendarEvent) – a definovat vztah mezi nimi.
## Princip datového modelu
Každý klient má vlastní identifikační číslo, název a barvu. Jeden klient může mít libovolný počet kalendářových událostí. Samotná událost nebude obsahovat informaci o své barvě. Místo toho bude obsahovat identifikátor klienta, od kterého se barva následně odvodí.

Jedná se o vztah 1:N (one-to-many), tedy jeden klient může mít více událostí, ale každá událost patří právě jednomu klientovi. Výhodou tohoto řešení je především centralizovaná správa barev. Pokud změníme barvu klienta, nemusíme samostatně upravovat všechny jeho události.

## Vytvoření balíčku pro datové modely
Pro zachování přehledné struktury projektu oddělíme datové modely od uživatelského rozhraní.

V levém panelu si najdeme soubor `App\kotlin+java\com.example.colorCalendar` a klikneme na něj pravým tlačítkem. Zvolením **New -> Package** vytvoříme nový balíček s názvem `com.example.colorCalendar.model`

Do tohoto balíčku budeme ukládat jednotlivé datové třídy.

## Datový model klienta
Klikneme pravým tlačítkem na vytvořený balíček `model` a vybereme **New -> Kotlin Class/File -> Class** a pojmenujeme ho _Clients_. 

2.3