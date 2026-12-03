Jako první věc si popíšeme přípravu vývojového prostředí a vytvoříme nový Android Studio projekt. Budeme používat programovací jazyk Kotlin a framework Jetpack Compose, který umožňuje vytvářet uživatelské rozhraní přímo pomocí Kotlin kódu.

## Android Studio
_Android Studion lze stáhnout z [oficiálních stránek](https://developer.android.com/studio)._

Po spuštění Android Studia vytvoříme nový projekt kliknutím na **New Project**, vybereme možnost **Phone and Tablet - Empty Activity** a klikneme na **Next**.

Pro základní údaje zadáme jméno (Name) ColorCalendar, Package name se vytvoří automaticky com.example.colorcalendar, Language necháme Kotlin, Minimum SDK zvolíme API 24 (Android 7.0) a Build configuration language necháme Kotlin DSL (build.gradle.kts). Klikneme na **Finish**.

Android Stuido automaticky vytvoří potřebné konfigurační soubory.

## Struktura projektu
V tuto chvíli pro pokročení do programovací části nás bude zajímat několik souborů. V levé části se nachází struktura projektu dle souborů a adresářů, kdy každý má svou funkci.
> _Poznámka: Pro lepší orientaci je důležité, že si zvolíme záložku Android v levém horním rohu._

### Nejdůležitější soubory pro nás budou:
App\kotlin+java\com.example.ColorCalendar\MainActivity.kt: představuje hlavní vstupní bod pro uživatelské rozhraní. Pro JetpackCompose je typická funkce onCreate(), která pomocí setContent nastavuje obsah obrazovky.

App\manifests\AndroidManifest.xml: je prostor pro definování aktivit aplikace a požadovaných oprávnění.

Gradle Scrips\build.gradle.kts _(Module:app)_: je konfigurační soubor nástroje Gradle, který slouží pro určení způsobu sestavení aplikace a její závislosti.

## Vytvoření emulátoru
Android studio nabízí funkci zabudovaného emulátoru zařízení, které slouží k okamžitému testování aplikace. V pravé vertikální liště si můžeme otevřít Device Manager a kliknutím na symbol + vytvořit nové zařízení. Po přidání například Pixel 8 kliknutím na symbol spuštění se nám nastartuje emulátor a další záložkou v boční liště (Running Devices) si zobrazíme emulované zařízení.

## Prvnotní spuštění
Že spuštění aplikace funguje si můžeme ověřit tím, že na horní liště klikneme na zelený symbol spuštění "run 'app'". V tuto chvíli by se měla otevřít prázdná obrazovka s nápisem "Hello Android!".