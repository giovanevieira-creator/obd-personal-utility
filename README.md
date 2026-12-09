# OBD Personal Utility — Pacote PWA para Android (APK via PWABuilder)

Este pacote contém todos os arquivos prontos para publicar o **OBD Personal Utility** no GitHub Pages e gerar o arquivo **APK Android** pelo PWABuilder, sem precisar instalar o Android Studio.

## Conteúdo do Pacote
- `index.html` — Aplicativo completo OBD Personal Utility com suporte a PWA e Web Bluetooth (BLE)
- `manifest.json` — Manifesto Web App configurado para pontuação máxima no PWABuilder
- `sw.js` — Service Worker para funcionamento offline e instalação nativa
- `icons/` — Ícones PNG (`192x192`, `512x512` e `512x512` maskable)

## Passo 1: Publicar no GitHub Pages (Gratuito)
1. Acesse **github.com** e crie um novo repositório público (ex.: `obd-personal-utility`).
2. Clique em **Add file > Upload files** e envie todos os arquivos e a pasta `icons/` que estão dentro deste ZIP (mantenha `index.html`, `manifest.json` e `sw.js` na raiz do repositório).
3. Clique em **Commit changes**.
4. Vá em **Settings > Pages**.
5. Em **Build and deployment > Branch**, selecione `main` e pasta `/ (root)`, depois clique em **Save**.
6. Aguarde cerca de 1 a 2 minutos até aparecer o link HTTPS do seu app (ex.: `https://seu-usuario.github.io/obd-personal-utility/`).

## Passo 2: Gerar o APK pelo PWABuilder
1. Acesse **https://www.pwabuilder.com**.
2. Cole a URL do seu GitHub Pages e clique em **Start**.
3. O PWABuilder vai validar automaticamente o `manifest.json`, os ícones e o `sw.js`.
4. Clique em **Package for Stores**.
5. No card **Android**, clique em **Generate Package** (mantenha **Trusted Web Activity** selecionado).
6. Clique em **Download Package** para baixar o ZIP gerado pelo PWABuilder — dentro dele estará o arquivo `.apk` pronto para instalar no celular Android.

## Dica de Uso no Android
- Para conectar a um adaptador real via **Bluetooth BLE** (Vgate iCar Pro BLE, Vlinker MC+/FD+, OBDLink CX, etc.), ative o Bluetooth e a Localização no Android ao abrir o app.
- Você também pode instalar o app direto pelo Chrome sem gerar APK: abra a URL do GitHub Pages no celular e toque em **Menu > Instalar aplicativo**.
