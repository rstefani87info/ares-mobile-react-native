# @ares/mobile-react-native (Mobile Module)

## Descrizione
Applicazione client mobile per l'ecosistema aReS.
Basata su React Native 0.72.6 e React 18.2.0, consuma il core logico e i componenti UI forniti da `@ares/react`.

## Compatibilità Sistemi Operativi (React Native 0.72)

Per garantire una solida retrocompatibilità con i dispositivi in uso, la versione 0.72 di React Native copre le seguenti versioni minime dei sistemi operativi:

### 🤖 Android
- **Versione Minima**: Android 5.0 (Lollipop) - API Level 21.
- **Supporto Target**: Android 13 (API Level 33) consigliato come target SDK.

### 🍏 iOS
- **Versione Minima**: iOS 12.4.
- **Supporto Target**: Compatibile pienamente con le versioni moderne (iOS 16+), assicurando l'esecuzione su iPhone meno recenti (es. iPhone 5S/6 in poi compatibili con iOS 12).

### 🪟 Microsoft / Windows
- Tramite l'estensione **React Native for Windows** (`react-native-windows`), è possibile compilare l'applicazione per la piattaforma UWP (Universal Windows Platform).
- **Versione Minima**: Windows 10 (versione 10.0.16299.0 o successiva) / Windows 11.
- *Nota*: L'integrazione Windows richiederà l'installazione del pacchetto specifico `react-native-windows` alla medesima versione minor (0.72.x) del framework base.

## Architettura
- **Navigazione**: `@react-navigation/native` configurato con stack o bottom tabs native.
- **UI**: Rendering di componenti nativi iOS/Android guidati dalla logica astratta nel modulo base.
