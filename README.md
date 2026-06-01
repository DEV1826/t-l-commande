# 📱 Universal Remote — React Native CLI

Application de télécommande universelle utilisant le **port IR natif** du téléphone Android.
Bascule automatiquement en mode simulation sur iOS ou appareils sans port IR.

## Prérequis

- Node.js 18+
- JDK 17 (Android)
- Android Studio + SDK (Android)
- Xcode 15+ (iOS, Mac uniquement)
- React Native CLI : `npm install -g react-native-cli`

## Installation

```bash
# 1. Installer les dépendances JS
npm install

# 2. Android — lier les modules natifs (autolink RN 0.60+)
cd android && ./gradlew clean && cd ..

# 3. iOS
cd ios && pod install && cd ..
```

## Lancement

```bash
# Démarrer Metro bundler
npm start

# Android (dans un autre terminal)
npm run android

# iOS
npm run ios
```

## Appareils avec port IR intégré (Android)

| Marque | Modèles |
|--------|---------|
| Xiaomi / Redmi / Poco | La majorité des modèles |
| Huawei / Honor | Séries P, Mate (anciens) |
| Samsung | Galaxy S4, S5 |
| LG | G2, G3, G4 |
| HTC | One M7, M8 |
| Asus | ZenFone 2 |

**Vérifier** : cherchez "IR blaster" dans les spécifications de votre téléphone.

## Fonctionnement sans port IR

Sur un téléphone sans IR ou sur iOS, l'app fonctionne en **mode simulation** :
- Les commandes sont loggées dans la console
- L'interface est entièrement fonctionnelle
- Utile pour développer et tester l'UI

## Structure du projet

```
UniversalRemote/
├── index.js                    Point d'entrée RN CLI
├── App.tsx                     Root avec GestureHandler + SafeArea
├── src/
│   ├── screens/
│   │   ├── RemoteScreen.tsx    Télécommande principale
│   │   ├── ScenesScreen.tsx    Macros / scènes
│   │   └── SettingsScreen.tsx  Config + apprentissage IR
│   ├── components/
│   │   ├── RemoteButton.tsx    Bouton animé (spring)
│   │   ├── NavPad.tsx          Pavé directionnel
│   │   ├── NumPad.tsx          Pavé numérique
│   │   ├── VolumeControls.tsx  Volume + chaînes
│   │   └── DeviceSelector.tsx  Sélecteur horizontal
│   ├── hooks/
│   │   ├── useIR.ts            Envoi commandes IR
│   │   └── useDevices.ts       Gestion appareils
│   ├── store/
│   │   └── remoteStore.ts      Zustand — état global
│   ├── services/
│   │   └── IRService.ts        Port IR natif + fallback simulation
│   ├── data/
│   │   └── devices.ts          Appareils + codes Pronto hex
│   ├── theme/
│   │   └── index.ts            Design tokens
│   └── navigation/
│       └── AppNavigator.tsx    Bottom tabs
```

## Dépendances principales

| Package | Usage |
|---------|-------|
| `react-native` 0.75 | Framework (CLI, pas Expo) |
| `react-native-ir-manager` | Port IR natif Android |
| `react-native-haptic-feedback` | Retour haptique |
| `react-navigation` v6 | Navigation bottom tabs |
| `react-native-gesture-handler` | Gestes natifs |
| `zustand` | État global |
| `@react-native-async-storage/async-storage` | Persistance |

## Ajouter un appareil

Éditez `src/data/devices.ts` :

```ts
// 1. Ajouter les codes IR (format Pronto hex)
export const IR_CODES = {
  // ...
  mon_appareil: {
    power: '0000 006D 0022 0002',
    vol_up: '0000 006D 0022 0003',
    // ...
  },
};

// 2. Ajouter l'appareil à INITIAL_DEVICES
{
  id: 'mon-appareil-1',
  name: 'Mon Appareil',
  brand: 'Marque',
  type: 'tv',         // tv | decoder | ac | soundbar | projector | dvd
  protocol: 'IR',
  isOnline: true,
  isPoweredOn: false,
  icon: '📺',
  irCodes: IR_CODES.mon_appareil,
}
```

## Trouver des codes IR

- **LIRC database** : http://lirc-remotes.sourceforge.net
- **ControlTower** : https://www.remotecentral.com/cgi-bin/codes
- **Apprentissage** : onglet Réglages → "Démarrer l'apprentissage"

## Permission Android requise

Dans `android/app/src/main/AndroidManifest.xml` :
```xml
<!-- Ajoutée automatiquement par react-native-ir-manager -->
<uses-feature android:name="android.hardware.consumerir" android:required="false" />
```

## Roadmap

- [ ] Persistance AsyncStorage (appareils + codes appris)
- [ ] Formulaire ajout d'appareil depuis l'UI
- [ ] Support Home Assistant via API REST
- [ ] Widget écran verrouillé (Android)
- [ ] Thème clair
