# Azul Profundo para Thunderbird

![Thunderbird com o tema Azul Profundo](../imagens/thunderbird.png)

## Instalar

1. No Thunderbird, abra **Extensões e temas**.
2. Procure por **Azul Profundo** e clique em **Adicionar ao Thunderbird**.

Para instalar manualmente, baixe `azul-profundo-thunderbird.xpi` em [Releases](https://github.com/caetanofacco/azul-profundo/releases). Em **Extensões e temas**, clique na engrenagem, escolha **Instalar extensão de um arquivo** e selecione o `.xpi`.

## Mensagens e Configurações (opcional)

O tema não alcança o corpo das mensagens, a área de escrita nem as Configurações. O arquivo `chrome/userContent.css` cuida dessas partes e é recomendado para ter o visual completo.

1. Em **Configurações > Geral**, abra o **Editor de configurações** no fim da página.
2. Mude `toolkit.legacyUserProfileCustomizations.stylesheets` para `true`.
3. Em **Ajuda > Informações para resolver problemas**, abra a **Pasta do perfil**.
4. Copie a pasta `chrome` para dentro dela.
5. Reinicie o Thunderbird.

Se você já tem esse arquivo no perfil, junte o conteúdo em vez de substituir. Atualizações do Thunderbird podem exigir ajustes nele.

Para desfazer, apague o arquivo do tema da pasta `chrome` e reinicie o Thunderbird.

## Installation

1. In Thunderbird, open **Add-ons and Themes**.
2. Search for **Azul Profundo** and click **Add to Thunderbird**.

To install it manually, download `azul-profundo-thunderbird.xpi` from [Releases](https://github.com/caetanofacco/azul-profundo/releases). In **Add-ons and Themes**, click the gear, choose **Install Add-on From File** and select the `.xpi`.

### Messages and Settings (optional)

The theme cannot reach the message body, the compose area or Settings. The `chrome/userContent.css` file takes care of those parts and is recommended for the full look.

1. In **Settings > General**, open the **Config Editor** at the bottom of the page.
2. Set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
3. In **Help > Troubleshooting Information**, open the **Profile Folder**.
4. Copy the `chrome` folder into it.
5. Restart Thunderbird.

If you already have this file in your profile, merge the contents instead of replacing it. To undo, delete the theme file from the `chrome` folder and restart Thunderbird.

## Telas

Imagens feitas com o arquivo opcional `userContent.css`.

### Agenda

![Agenda do Thunderbird na visão de mês](../imagens/thunderbird-agenda.png)

### Escrita

![Janela de escrita do Thunderbird](../imagens/thunderbird-escrita.png)
