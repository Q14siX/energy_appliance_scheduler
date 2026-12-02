# Energy Appliance Scheduler – Releases

**Aktuelle Version / Current version** `20261202.181942`

**Vorherige Version / Previous version** `20261202.180743`

## 20261202.181942

- **Deutsch:** Die Preisquellen werden unabhängig vom Scheduler geladen. Eine fehlgeschlagene Einrichtung von Energy Storage Control oder Energy Price Insights blockiert den Konfigurationsdialog des Schedulers dadurch nicht mehr über die Home-Assistant-Ladereihenfolge. Beide Preisquellen stehen weiterhin zur Auswahl. Nach dem Update Home Assistant neu starten.
- **English:** Price providers load independently of the scheduler. A failed Energy Storage Control or Energy Price Insights setup can no longer block the scheduler’s configuration flow through Home Assistant’s dependency ordering. Both price providers are still selectable. Restart Home Assistant after updating.

## 20261202.180743

### Deutsch

- **Energy Price Insights als Preisquelle.** Der Scheduler nutzt den Günstigphasensensor, den Binärsensor „Aktuell günstig“ und den aktuellen Strompreis eines Energy-Price-Insights-Geräts. Energy Storage Control bleibt als Preisquelle verfügbar.
- **Prognose und Günstigphasen.** Der Scheduler berücksichtigt die tatsächlichen Intervallgrenzen und zieht bei Bedarf die Tagesprognosen von Energy Price Insights heran. Die Preisquelle muss EUR/kWh liefern.
- **Bestehende Einrichtung umstellen.** Nach dem HACS-Update Home Assistant neu starten. Unter **Einstellungen → Geräte & Dienste → Energy Appliance Scheduler → Konfigurieren** die drei Entitäten desselben Energy-Price-Insights-Geräts auswählen und den Dialog speichern. Geräte und Startaktionen bleiben erhalten.
- **Prüfung.** Quellenauswahl, aktuelle und kommende Günstigphasen, Preislücken und bisheriges Verhalten mit Energy Storage Control lokal geprüft. Der Live-Test in Home Assistant steht aus.

### English

- **Energy Price Insights as a price source.** The scheduler uses the favorable-phase sensor, favorable-now binary sensor, and current-price sensor from one Energy Price Insights device. Energy Storage Control remains available as a price source.
- **Forecasts and favorable phases.** The scheduler honors actual price interval boundaries and uses the Energy Price Insights daily forecasts when needed. The price source must supply EUR/kWh.
- **Switch an existing setup.** Restart Home Assistant after the HACS update. Go to **Settings → Devices & services → Energy Appliance Scheduler → Configure**, select the three entities from the same Energy Price Insights device, and save. Configured appliances and start actions are preserved.
- **Verification.** Source selection, active and upcoming favorable phases, forecast gaps, and legacy Energy Storage Control behavior were checked locally. A live Home Assistant test is pending.
