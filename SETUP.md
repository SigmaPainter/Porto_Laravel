# Laravel-project lokaal opstarten (Omarchy / Arch Linux)

Wanneer je het project opnieuw clonet op een andere machine, moeten de dependencies, PHP-extensies en lokale database opnieuw worden ingesteld.

## 1. Repository clonen

```bash
git clone git@github.com:Znooptokkie/Porto_Laravel.git Porto
cd Porto
```

## 2. PHP-dependencies installeren

```bash
composer install
```

Hiermee worden de PHP-dependencies uit `composer.lock` geïnstalleerd.

**Benodigde PHP-extensie: `iconv`**

In `/etc/php/php.ini`:

```ini
extension=iconv
```

De puntkomma (`;`) voor de extensie verwijderen als deze er staat.

## 3. Node-dependencies installeren

```bash
npm install
```

Hiermee worden de JavaScript- en frontenddependencies uit `package-lock.json` geïnstalleerd.

## 4. Omgevingsbestand instellen

Controleer of `.env` bestaat. Zo niet:

```bash
cp .env.example .env
```

Genereer vervolgens een applicatiesleutel:

```bash
php artisan key:generate
```

Controleer de lokale configuratie in `.env`, waaronder:

```env
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=sqlite
```

## 5. SQLite instellen

In `/etc/php/php.ini` moeten de volgende extensies actief zijn:

```ini
extension=pdo_sqlite
extension=sqlite3
```

Controleer of PHP ze laadt:

```bash
php -m | grep -i sqlite
```

Verwachte uitvoer:

```text
pdo_sqlite
sqlite3
```

Maak het lokale databasebestand aan als het nog niet bestaat:

```bash
touch database/database.sqlite
```

## 6. Database migreren

```bash
php artisan migrate
```

Hiermee worden de databasetabellen aangemaakt, waaronder de sessietabel.

## 7. Database seeden

```bash
php artisan db:seed
```

Hiermee wordt de standaard `DatabaseSeeder` uitgevoerd en worden de benodigde basisgegevens in de database geplaatst.

## 8. PHP Intl-extensie activeren

De applicatie gebruikt `NumberFormatter` in de Nederlandse vertalingen.

Activeer daarom in `/etc/php/php.ini`:

```ini
extension=intl
```

Controleer:

```bash
php -m | grep -i intl
```

Verwachte uitvoer:

```text
intl
```

## 9. Laravel-cache legen

```bash
php artisan config:clear
```

Hiermee worden eventueel gecachte configuratie-instellingen opnieuw ingeladen.

## 10. Applicatie starten

Start de Laravel-ontwikkelserver:

```bash
php artisan serve
```

Start in een tweede terminal de Vite-ontwikkelserver:

```bash
npm run dev
```

De website is vervolgens beschikbaar op:

http://127.0.0.1:8000

---

## Benodigde PHP-extensies

Op deze installatie zijn de volgende extensies nodig gebleken:

- `iconv`
- `pdo_sqlite`
- `sqlite3`
- `intl`

Configuratiebestand:

```text
/etc/php/php.ini
```

## Belangrijk

- Gebruik `composer install` in plaats van `composer update`. Zo worden de vastgelegde dependencyversies gebruikt.
- Gebruik `npm install` in plaats van `npm update`.
- Voer `php artisan migrate` uit voordat je seeders uitvoert.
- Voer `php artisan db:seed` uit om de basisgegevens te vullen.
- Gebruik niet zomaar `php artisan migrate:fresh`: dit verwijdert alle bestaande tabellen en gegevens.
- Start zowel `php artisan serve` als `npm run dev` om lokaal met Laravel en Vite te werken.
