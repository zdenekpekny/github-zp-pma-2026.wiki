Jako první věc si popíšeme přípravu vývojového prostředí a vytvoříme nový Android Studio projekt. Budeme používat programovací jazyk Kotlin a framework Jetpack Compose, který umožňuje vytvářet uživatelské rozhraní přímo pomocí Kotlin kódu.

## Android Studio
_Android Studion lze stáhnout z [oficiálních stránek](https://developer.android.com/studio)._

Po spuštění Android Studia vytvoříme nový projekt kliknutím na **New Project**, vybereme možnost **Phone and Tablet - Empty Activity** a klikneme na **Next**.

Pro základní údaje zadáme jméno (Name) ColorCalendar, Package name se vytvoří automaticky com.example.colorcalendar, Language necháme Kotlin, Minimum SDK zvolíme API 24 (Android 7.0) a Build configuration language necháme Kotlin DSL (build.gradle.kts). Klikneme na **Finish**.

Android Stuido automaticky vytvoří potřebné konfigurační soubory.

## Struktura projektu
V levé části najdeme panel **Project**, zde nalezneme 