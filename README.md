# Dihomecare – App Android

Projeto Capacitor que embrulha o `www/index.html` (Dihomecare) num app Android.
Tudo funciona **offline**: Tailwind, ícones e fonte são empacotados dentro do app.

## O que instalar (uma vez só)
1. **Node.js 20 ou superior** – https://nodejs.org
2. **Android Studio** (já inclui o JDK e o SDK Android) – https://developer.android.com/studio

## Passo a passo

Abra um terminal **dentro desta pasta** e rode:

```bash
# 1. Dependências do projeto
npm install

# 2. Capacitor (núcleo, ferramenta de linha de comando e plataforma Android)
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli

# 3. Gera os arquivos locais (Tailwind, ícones, fonte)
npm run prepare:web

# 4. Cria o projeto Android (só na primeira vez)
npx cap add android

# 5. Copia o site para dentro do app
npx cap sync android

# 6. Abre no Android Studio
npx cap open android
```

## Gerar o APK pelo GitHub (sem instalar nada)
1. Crie um repositório no GitHub e envie esta pasta inteira (inclusive a pasta oculta `.github`).
2. Abra a aba **Actions**. A cada envio na branch `main` o APK é gerado automaticamente. Também dá para clicar em **Gerar APK > Run workflow**.
3. Quando terminar (uns 5 a 10 minutos), abra a execução e baixe o arquivo **dihomecare-apk** em *Artifacts*. Dentro do zip está o `app-debug.apk`.
4. Copie o APK para o celular e instale (é preciso permitir "instalar apps de fontes desconhecidas").

Esse APK é de teste (debug). Para a Play Store ainda é preciso gerar um AAB assinado, como explicado abaixo.

## No Android Studio
- Espere o Gradle terminar de sincronizar (barra de progresso embaixo).
- **Testar:** ligue o celular com *Depuração USB* (ou crie um emulador em *Device Manager*) e clique no botão ▶ **Run**.
- **Gerar APK para instalar direto no celular:** menu *Build > Build Bundle(s) / APK(s) > Build APK(s)*.
- **Gerar AAB para a Play Store:** menu *Build > Generate Signed Bundle / APK…* e escolha *Android App Bundle*. Guarde bem o arquivo de chave (keystore) e a senha: sem eles você não consegue atualizar o app depois.

## Depois de editar o `www/index.html`
```bash
npm run sync
```
e rode o app de novo no Android Studio.

## Ícone e tela de abertura
O app sai com o ícone padrão do Capacitor. Para trocar: no Android Studio, clique com o botão direito em `app/res` > *New > Image Asset* e envie o seu logo.

## Antes de publicar na Play Store
- Cadastro, verificação de COREN, Pix, chat e assinatura hoje são **simulados** (os dados ficam só na memória da página). Para um app real é preciso um backend e integrações de verdade.
- O app pede CPF e lida com dados de saúde: é necessária **política de privacidade** e atenção à **LGPD**.
- Conta de desenvolvedor na Google Play: taxa única de US$ 25.
