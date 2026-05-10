# CentraScan Wi-Fi

**Scanner Wi-Fi natif macOS** — produit un export `.json` structuré (sessions de scan + réseaux + connexion active) à partir de l'API CoreWLAN d'Apple.

> Conçu pour macOS Tahoe (26+) sur Apple Silicon · Distribué par **Marc Christiaens / mx-ch**

---

## Fonctionnalités

- Scan natif via **CoreWLAN** (l'outil `airport` est déprécié depuis macOS 14, `wdutil` masque les BSSID)
- Indicateurs **RSSI / Bruit / SNR** avec qualification couleur (vert/jaune/orange/rouge)
- Détection automatique de **bande** (2.4 / 5 / 6 GHz), **canal**, **largeur**, **sécurité** (WPA2/WPA3/SAE/Open…)
- Lookup **fabricant via OUI** (Apple, TP-Link, Cisco, Ubiquiti, Free, Orange…)
- Export **JSON** conforme au schéma `ScanSession` (session + réseaux + `connectedInfo`)
- Géolocalisation **optionnelle** (CLLocation) pour cartographie ultérieure
- Historique multi-sessions en mémoire, export d'une session ou de l'historique complet
- 100 % SwiftUI, **aucune dépendance externe**, aucun service cloud

## Schéma JSON exporté

```json
{
  "scanSessionId": "f1a2b3c4-...",
  "startAt": "2026-05-10T11:30:00Z",
  "endAt": "2026-05-10T11:30:05Z",
  "location": { "lat": 48.678, "lon": 2.345 },
  "interface": "en0",
  "macAddress": "xx:xx:xx:xx:xx:xx",
  "osVersion": "Version 26.0 (Build ...)",
  "wifiNetworks": [
    {
      "ssid": "MyWiFi",
      "bssid": "aa:bb:cc:dd:ee:ff",
      "manufacturer": "Apple, Inc.",
      "band": "5 GHz",
      "channel": 36,
      "bandwidth": 80,
      "rssi": -62,
      "noise": -95,
      "snr": 33,
      "security": "WPA3-SAE",
      "phyMode": null,
      "isConnected": true
    }
  ],
  "connectedInfo": {
    "ssid": "MyWiFi",
    "bssid": "aa:bb:cc:dd:ee:ff",
    "ipAddress": "192.168.1.15",
    "gateway": "192.168.1.1",
    "dnsServers": ["1.1.1.1", "8.8.8.8"],
    "phyRate": 867
  }
}
```

## Pré-requis

- macOS Tahoe (26+) sur Apple Silicon (M1/M2/M3/M4)
- Xcode Command Line Tools : `xcode-select --install`
- Aucun compte développeur Apple requis (signature **ad-hoc**)

## Build local

```bash
git clone https://github.com/<ton-user>/centrascan-wifi.git
cd centrascan-wifi
chmod +x Scripts/*.sh
./Scripts/build.sh
```

Sortie :

```
build/CentraScan Wi-Fi.app
build/CentraScan-Wi-Fi-1.0.0.dmg
```

Tu peux glisser le `.dmg` dans une release GitHub.

## Première ouverture (signature ad-hoc)

L'app n'étant pas notarisée par Apple, Gatekeeper la bloque par défaut :

1. **Clic droit** sur `CentraScan Wi-Fi.app` → **Ouvrir** → **Ouvrir** (à faire une seule fois)
2. macOS demandera l'**autorisation Localisation** : **accepter**, sinon Apple masque les BSSID/SSID complets (contrainte imposée depuis macOS 14)

## Mettre à jour la base OUI (optionnel)

Le fichier `Sources/OUILookup.swift` est livré avec ~80 fabricants courants. Pour la base IEEE complète (~33 000 entrées) :

```bash
./Scripts/update_oui.sh
./Scripts/build.sh
```

## Publier sur GitHub Releases

```bash
VERSION=1.0.0
gh release create "v${VERSION}" \
    "build/CentraScan-Wi-Fi-${VERSION}.dmg" \
    --title "v${VERSION}" \
    --notes "Première release publique"
```

## Architecture

```
Sources/
  App.swift              # Point d'entrée @main SwiftUI
  ContentView.swift      # NavigationSplitView + toolbar export
  Components.swift       # NetworkRow / NetworkDetailView / MetricBadge
  Models.swift           # ScanSession / WifiNetwork / ConnectedInfo + Codable
  ScanManager.swift      # Wrapper CoreWLAN + construction des sessions
  LocationPermission.swift # Gestion CLLocation (requis macOS 14+)
  NetworkInfo.swift      # IPv4 / gateway / DNS via getifaddrs + scutil
  OUILookup.swift        # Lookup fabricant à partir du BSSID
Resources/
  Info.plist             # Permissions location + bundle metadata
  Logo.png               # Source de l'AppIcon (1024×1024)
Scripts/
  build.sh               # Compile, génère .icns, signe ad-hoc, produit .dmg
  update_oui.sh          # Régénère OUILookup.swift depuis IEEE
```

## Limitations connues

- L'API CoreWLAN ne renvoie pas le `phyMode` (802.11ac/ax/be) de manière fiable depuis macOS 14 : champ laissé `null`.
- Les BSSID/SSID sont masqués par macOS si l'autorisation Localisation est refusée.
- `wdutil` n'est pas utilisé : il nécessite `sudo` et masque le BSSID actif depuis macOS Sonoma.

## Licence d’évaluation
© Copyright © [05/2026] [M. Christiaens - mx-ch]. Tous droits réservés.

L’auteur concède à l’utilisateur une licence limitée, non exclusive et non transférable pour installer et utiliser ce logiciel uniquement à des fins de test et d’évaluation.

Il est strictement interdit à l’utilisateur, sans l’accord écrit préalable de l’auteur :
– de modifier, adapter, traduire tout ou partie du code source ou du logiciel,
– de décompiler, désassembler ou procéder à toute forme d’ingénierie inverse,
– de redistribuer, publier, transférer, prêter ou vendre le logiciel, en tout ou partie, à des tiers,
– d’utiliser le logiciel à des fins commerciales.

Le logiciel est fourni « en l’état », sans aucune garantie de quelque nature que ce soit. L’auteur ne pourra en aucun cas être tenu responsable de tout dommage direct ou indirect résultant de l’utilisation du logiciel
