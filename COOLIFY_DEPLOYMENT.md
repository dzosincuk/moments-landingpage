# Řízené produkční nasazení

Stávající aplikace běží na VPS v Coolify. Autoritativní postup je
[`zosiii-operations/docs/MAINTENANCE.md`](https://github.com/dzosincuk/zosiii-operations/blob/main/docs/MAINTENANCE.md).

1. Připrav změnu na vlastní větvi a otevři nedraftový PR.
2. Vyčkej na úspěšné testy, ověření npm původu a strict image scan.
3. Použij čistý checkout aktuálního operations `main` a čistý checkout PR:

   ```sh
   ./scripts/release-coolify-application.sh --production /absolutni/cesta/moments-landingpage
   ```

Brána sama mergne ověřený PR, ověří shodu Git tree, připne přesný commit
a nasadí aplikaci. Následuje kontrola health, veřejné HTTPS odpovědi a
skutečného runtime image bez HIGH/CRITICAL nálezů. Při selhání brána vrátí
předchozí commit. Úspěch potvrzuje `release=verified`.

PR nemerguj ručně, nepoužívej Coolify Redeploy a nezapínej Auto Deploy.
Schválené rutinní aktualizace zpracovává centrální dependency autopilot přes
stejnou release bránu. Konfigurace domén a runtime secrets zůstává v Coolify;
secrets nepatří do Git ani logů. Databázové nebo infrastrukturní změny
vyžadují samostatný operations release a ověřenou zálohu.
