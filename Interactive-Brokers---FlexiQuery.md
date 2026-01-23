Prihlaste se do weboveho Account Managementu a v menu Reports / Flex Queries a vytvorit novy dotaz

## Nastavení exportu v IBKR (Flex Query)

V nastavení Flex Query je potřeba zapnout tyto sekce (v IBKR jsou v angličtině):

- Corporate Actions
- Option Exercises, Assignments and Expirations
- Trades

Poznámka: později přidáme podporu i pro sekce Dividends a Interest.

## Doporučené nastavení formátu

Vyberte export do CSV a použijte toto nastavení:

- Models: all
- Format: CSV
- Include header and trailer records? NO
- Include column headers? YES
- Include section code and line descriptor? NO
- Period: Last Month (nebo co chcete - dá se měnit)
- Date format: yyyyMMdd
- Time Format: HHmmss
- Date/Time separator: ; (semi-colon)
- Profit and Loss: Default
- Include Canceled Trades? NO
- Include Currency Rates? NO
- Include Audit Trail Fields: NO
- Display Account Alias in Place of Account ID: NO
- Breakout by Day?: NO

---

- Tento formát obsahuje jednotlivé obchody (nedělá žádné seskupení).
- Obsahuje datum vypořádání.
- Obsahuje corporate aktivity jako split, reverse split, merger (pokud je zapnutá sekce Corporate Actions).
