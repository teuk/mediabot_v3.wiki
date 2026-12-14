# !convert — Units and currencies · Unités et devises

[Français](#français) · [English](#english) · [Unités / Units](#units) · [Devises / Currencies](#currencies) · [Command reference](Command-reference)

```irc
!convert 12,50 euros en dollars canadiens
!convert 100 USD to GBP
!convert 5 pieds en cm
!convert 32 °F to °C
```

**3.10dev · MB1656** · Commande publique en salon / Public channel command.
Remplace `!` par le préfixe de ton bot si nécessaire. Use your bot’s configured prefix in place of `!`.

## Français

Indique la quantité, puis l’unité de départ et celle d’arrivée. Utilise deux unités de la même famille ou deux devises. Le bot répond dans le salon. L’aide et les erreurs te parviennent en notice privée.

```text
!convert [fr] <valeur> [de] <départ> [en|vers|à|a|->|→] <arrivée>
!convert aide [fr|en]
!convert unités [famille ou unité]
!convert devises [initiale ou code]
```

Les crochets indiquent un élément facultatif. Choisis un seul séparateur ou omets-le. Ne tape ni les crochets ni les chevrons. Tu peux mélanger les noms français, les noms anglais et les symboles. Ajoute `fr` juste après la commande pour forcer le français.

| Besoin | Commande à copier | Résultat ou action |
| --- | --- | --- |
| Changer des euros | `!convert 12,50 € en CAD` | Montant estimé en dollars canadiens et date du taux |
| Utiliser deux devises hors euro | `!convert 50 de livres sterling vers francs suisses` | GBP vers CHF |
| Utiliser la notation courte | `!convert 100USD EUR` | USD vers EUR |
| Convertir une surface | `!convert 2,5 hectares en m²` | 25 000 m² |
| Convertir une température | `!convert -40 °C en °F` | −40 °F |
| Trouver une durée | `!convert 90 minutes en heures` | 1,5 h |
| Vérifier une unité | `!convert unités pieds` | Unités de longueur compatibles |
| Trouver les codes en C | `!convert devises C` | CAD, CHF, CNY et autres codes en C |
| Obtenir un exemple | `!convert devises CAD` | Exemple prêt à copier |

Les décimales acceptent la virgule ou le point. Écris `1250,50` pour mille deux cent cinquante et demi. N’utilise aucun séparateur de milliers. Tu peux écrire un signe, un exposant comme `1e3`, ou coller l’unité au nombre. Les arguments sont limités à 64 caractères. Les unités conservent le point décimal dans la réponse. Les devises utilisent la virgule en français.

### Corriger une erreur

| Saisie | Ce qui bloque | Correction |
| --- | --- | --- |
| `!convert 10 EUR` | La cible manque | `!convert 10 EUR en USD` |
| `!convert 10 euros en CADD` | Code inconnu | `!convert devises C` puis `!convert 10 EUR en CAD` |
| `!convert 5 km en kg` | Longueur et masse | `!convert unités km` puis `!convert 5 km en mi` |
| `!convert 1,2.3 kg en g` | Deux séparateurs décimaux | `!convert 1,23 kg en g` |
| `!convert 1 kg en EUR` | Il faudrait un prix au kilo | `!convert 1 kg en g` ou `!convert 1 EUR en USD` |

Si aucun taux récent n’est disponible, réessaie dans une minute. Le bot n’invente aucun cours. Les conversions d’unités restent disponibles hors ligne.

## English

Enter the amount followed by the source and target. Choose two units in one family or two currencies. Results go to the channel. Help and errors arrive as private notices.

```text
!convert [en] <value> [from] <source> [to|in|into|->|→] <target>
!convert help [en|fr]
!convert units [family or unit]
!convert currencies [initial or code]
```

Brackets mark optional words. Pick one separator or leave it out. Omit the brackets and angle brackets when typing. English and French names can be mixed. Put `en` before the number to force English. After the source, `en` means the French equivalent of `to`.

| Task | Copy into IRC | Result or action |
| --- | --- | --- |
| Convert a cash amount | `!convert $25 to euros` | Estimated EUR amount with a dated rate |
| Use two non-euro currencies | `!convert 20 from Canadian dollars to Japanese yen` | CAD to JPY |
| Use short syntax | `!convert 10 GBP USD` | GBP to USD |
| Convert inches | `!convert 12 in cm` | 30.48 cm |
| Use inches as the target | `!convert 1 ft in in` | 12 in |
| Convert a speed | `!convert 36 km/h into m/s` | 10 m/s |
| Find compatible units | `!convert units fl oz` | Volume units |
| Browse currency codes | `!convert currencies C` | Codes starting with C |
| Get a working example | `!convert currencies JPY` | Sample conversion |

Use a dot or comma as the decimal mark. Enter `1250.50` without thousands separators. Signs, scientific notation such as `1e3` and attached units work. Arguments are limited to 64 characters. Unit results keep a decimal point. English currency results use a decimal point as well.

### Fix a command

| Input | Reason | Try this |
| --- | --- | --- |
| `!convert 10 GBP` | Missing target | `!convert 10 GBP to USD` |
| `!convert 10 USD to EURR` | Unknown code | `!convert currencies E` then `!convert 10 USD to EUR` |
| `!convert 1 ft to kg` | Different families | `!convert units ft` then `!convert 1 ft to cm` |
| `!convert 1,2.3 kg to g` | Two decimal marks | `!convert 1.23 kg to g` |
| `!convert 1 kg to EUR` | Requires a price per kilogram | `!convert 1 kg to g` or `!convert 1 EUR to USD` |

If rates are unavailable, retry in a minute. A missing quote never turns into a made-up result. Unit conversions stay available offline.

## Units

Utilise les noms de famille avec `!convert unités` ou les symboles dans les deux sens.
Use family names with `!convert units` or convert between any two symbols on the same row.

| Famille | Family | Symboles / Symbols |
| --- | --- | --- |
| Longueur | Length | `nm` `µm` `mm` `cm` `dm` `m` `km` `in` `ft` `yd` `mi` `nmi` |
| Masse | Mass | `mg` `g` `kg` `t` `oz` `lb` `st` |
| Température | Temperature | `°C` `°F` `K` |
| Volume | Volume | `ml` `cL` `dL` `L` `cm³` `m³` `fl oz` `cup` `pt` `qt` `gal` `galUK` |
| Vitesse | Speed | `m/s` `km/h` `mph` `kn` |
| Durée | Duration | `s` `min` `h` `d` `wk` |
| Données | Data | `bit` `kbit` `Mbit` `Gbit` `B` `kB` `MB` `GB` `TB` `KiB` `MiB` `GiB` `TiB` |
| Surface | Area | `mm²` `cm²` `m²` `km²` `in²` `ft²` `mi²` `ha` `acre` |
| Pression | Pressure | `Pa` `hPa` `kPa` `bar` `atm` `psi` |
| Énergie | Energy | `J` `kJ` `Wh` `kWh` `cal` `kcal` |
| Puissance | Power | `W` `kW` `MW` `hp` `ch` |
| Angle | Angle | `°` `rad` `turn` |
| Fréquence | Frequency | `Hz` `kHz` `MHz` `GHz` |

| Saisie / Input | Français | English |
| --- | --- | --- |
| `m`, `min`, `ms` | Mètre, minute, mètre par seconde | Metre, minute, metre per second |
| `gal`, `pt`, `cup`, `fl oz` | Mesures liquides américaines. `galUK` pour le gallon impérial | US liquid measures. Use `galUK` for the imperial gallon |
| `m2`, `m^2`, `m3` | Équivalents de m², m², m³ | Alternatives to m², m², m³ |
| `B`, `b`, `o`, `bit` | Les trois premiers valent un octet. Écris `bit` pour un bit | The first three mean one byte. Spell out `bit` for a bit |
| `Go`, `Gio`, `To` | GB décimal, GiB binaire, TB décimal | Decimal GB, binary GiB, decimal TB |
| `livres`, `pounds` | Masse avec kg, GBP avec une devise. Préfère `lb` ou `GBP` | Mass with kg, GBP with a currency. Prefer `lb` or `GBP` |
| `cup`, `CUP` | Tasse avec ml, peso cubain avec USD | Cup with ml, Cuban peso with USD |

## Currencies

**Français** · Les codes ne dépendent pas de la casse. `€` = EUR, `$` = USD, `CA$` = CAD, `AU$` = AUD, `£` = GBP et `¥` = JPY. Pour une devise ambiguë, utilise son code. Les noms courants tels que `dollars américains`, `dollars canadiens` et `francs suisses` fonctionnent aussi.

**English** · Codes are case-insensitive. Plain `dollars` and `$` mean USD. Use `CA$` or CAD for Canadian dollars, AUD for Australian dollars and CNY for Chinese yuan. Common names such as `euros`, `British pounds` and `Swiss francs` also work.

**160 codes reconnus / 160 recognized codes**

```text
AED AFN ALL AMD ANG AOA ARS AUD AWG AZN
BAM BBD BDT BHD BIF BMD BND BOB BRL BSD
BTN BWP BYN BZD CAD CDF CHF CLP CNH CNY
COP CRC CUP CVE CZK DJF DKK DOP DZD EGP
ERN ETB EUR FJD FKP GBP GEL GGP GHS GIP
GMD GNF GTQ GYD HKD HNL HTG HUF IDR ILS
IMP INR IQD IRR ISK JEP JMD JOD JPY KES
KGS KHR KMF KPW KRW KWD KYD KZT LAK LBP
LKR LRD LSL LYD MAD MDL MGA MKD MMK MNT
MOP MRU MUR MVR MWK MXN MYR MZN NAD NGN
NIO NOK NPR NZD OMR PAB PEN PGK PHP PKR
PLN PYG QAR RON RSD RUB RWF SAR SBD SCR
SDG SEK SGD SHP SLE SOS SRD SSP STN SVC
SYP SZL THB TJS TMT TND TOP TRY TTD TWD
TZS UAH UGX USD UYU UZS VES VND VUV WST
XAF XCD XCG XDR XOF XPF YER ZAR ZMW ZWG
```

### Taux de référence / Reference rates

[Frankfurter v2](https://frankfurter.dev/) · [Table EUR / EUR rates](https://api.frankfurter.dev/v2/rates?base=EUR)

Le signe `≈` indique une estimation hors frais. Le bot récupère une table en euros sans transmettre le montant, le pseudo ni le salon. Il la garde en mémoire au maximum une heure, jusqu’au changement de jour UTC. Pour deux devises hors euro, il divise le montant par le taux source puis le multiplie par le taux cible. Si les dates diffèrent, les deux apparaissent. Un cours absent, futur ou vieux de plus de sept jours ne sert pas au calcul.

The `≈` sign marks an estimate before fees. The bot requests one EUR table without sending the amount, nick or channel. It caches the table for up to one hour or until the UTC date changes. For a cross-rate, it divides the amount by the source rate and multiplies by the target rate. Two dates appear when publication dates differ. Missing, future or more than seven-day-old quotes are excluded.

[Everyday tools](Commands-tools#convert) · [All commands](Command-reference)
