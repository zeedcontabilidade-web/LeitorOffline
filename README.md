# Lector Offline — Android (Kotlin / Jetpack Compose)

Aplicativo de leitura offline (PDF, EPUB e TXT) e áudio em **Kotlin / Jetpack Compose** para Android (**`LectorClone`**, versão **v1.17.6 • build 40**, Android 8.0+ / `minSdk 26`, `targetSdk 34`).

## Principais recursos
- **Identidade visual âmbar** com transições suaves, barra inferior animada e temas **Claro** (`#D97706`), **Escuro** (`#F59E0B`) e **Sépia** (`#9A4A10`).
- **Multilíngue:** seleção e troca rápida de idioma entre **Português**, **Español** e **English**.
- **Tradução integrada:** tradução de texto e de capítulos com leitura em voz alta do texto traduzido (sem precisar de chave de API).
- **Vozes Fish Audio (`s3-pro-free` / `s3-pro`) + vozes do sistema + Piper TTS:** 23 vozes Fish Audio pré-programadas, suporte a vozes personalizadas por ID de referência e troca automática de idioma.
- **Sem chave de API embutida:** cada usuário cria e cola a própria chave pelo botão **Criar chave API** em `fish.audio` na aba **Vozes**.
- **Leitura offline e confortável:** suporte a PDF, EPUB e TXT, "Abrir com" do sistema (`ACTION_VIEW` / `ACTION_SEND`), biblioteca persistente, favoritos, progresso salvo, destaque karaokê, tela sempre acesa e exportação para MP3 (com opção **Ouvir MP3** direto ao finalizar).
- **Áudios do Drive e Catálogo do Drive:** streaming direto, download offline, links salvos, autoplay e ordenação crescente natural.
- **Títulos com rolagem contínua (`basicMarquee`)** e formatação limpa (`formatDisplayTitle`) no player de áudio, mini player flutuante, lista de livros e leitor.
- **Controles extras na aba Vozes:**
  - **Temporizador de leitura (Sleep Timer):** pausa automática após o tempo escolhido.
  - **Tempo de leitura:** estatísticas diárias e totais salvas localmente.
  - **Limpar cache:** libera arquivos temporários de áudio com um toque.
- **Backup e restauração (`.zip`):** exporta e importa índices da biblioteca, favoritos e links do Drive sem incluir chaves de API.

## Vozes Fish Audio pré-programadas (23)
- **Gerais (7):** Fernando, Rafael, Adrian, Ethan, Jordan, Hannah e Selene.
- **Português — PT-BR (7):** Narrador PT-BR (Profundo), Narrador PT-BR (Documentário), Narrador Português Claro, Narrador Português Claro II, Jovem Narrador Português, Narrador Expressivo Português e Narrador Claro Português.
- **Espanhol — ES (7):** Narrador Español Original, Narrador Español Castellano, GABRIEL VO (Español Profundo), Narrador Profundo (Español), Deep Español (Audiobook), Narrador Masculino Serio e Narrador Español Claro.
- **Inglês — EN (2):** British Narrator e Everyday English Narrator.

## Como compilar o APK no GitHub Actions
1. Acesse o repositório privado **`zeedcontabilidade-web/Leitor-Offline`**.
2. Envie o arquivo **`LectorClone_v1.17.6_AndroidProject.zip`** para a raiz do repositório (removendo versões `.zip` anteriores, se houver).
3. Mantenha o workflow em **`.github/workflows/build-apk.yml`**.
4. Abra a aba **Actions**, execute o workflow e aguarde ficar verde.
5. Role até **Artifacts** e baixe o APK gerado.

## Como instalar no Android
1. Baixe o `.apk` gerado no GitHub Actions para o celular.
2. Abra o arquivo e, se o Android pedir, autorize **Instalar apps desconhecidos** para o navegador ou gerenciador de arquivos.
3. Na 1ª abertura, escolha o idioma (**Português**, **Español** ou **English**) e, na aba **Vozes**, configure sua chave gratuita de `fish.audio`.
