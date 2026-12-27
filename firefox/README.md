# Azul Profundo para Firefox

![Firefox com o tema Azul Profundo](../imagens/firefox.png)

## Instalar

Abra a [página do tema](https://addons.mozilla.org/firefox/addon/azul-profundo-tema/) no Firefox e clique no botão de instalar.

Para instalar manualmente, baixe `azul-profundo-firefox.xpi` em [Releases](https://github.com/caetanofacco/azul-profundo/releases), abra o arquivo com o Firefox e confirme.

Para testar a partir do código, abra `about:debugging#/runtime/this-firefox`, clique em **Carregar extensão temporária** e escolha `tema/manifest.json`. O tema sai quando o Firefox é fechado.

## Menus e Configurações (opcional)

O tema não alcança o menu do botão direito, a busca da barra lateral nem as páginas internas, como as Configurações. Os arquivos da pasta `chrome` cuidam dessas partes. As abas, as barras e os menus principais já ficam azuis só com o tema.

No macOS, o menu do botão direito é desenhado pelo sistema e deve continuar com a aparência padrão.

1. Em `about:config`, mude `toolkit.legacyUserProfileCustomizations.stylesheets` para `true`.
2. Em `about:support`, abra a **Pasta do perfil**.
3. Copie a pasta `chrome` para dentro dela.
4. Reinicie o Firefox.

Se você já tem esses arquivos no perfil, junte o conteúdo em vez de substituir. Atualizações do Firefox podem exigir ajustes neles.

Para desfazer, apague os arquivos do tema da pasta `chrome` e reinicie o Firefox.

## Installation

Open the [theme page](https://addons.mozilla.org/firefox/addon/azul-profundo-tema/) in Firefox and click the install button.

To install it manually, download `azul-profundo-firefox.xpi` from [Releases](https://github.com/caetanofacco/azul-profundo/releases), open the file with Firefox and confirm.

### Menus and Settings (optional)

The theme cannot reach the right-click menu, the sidebar search or internal pages such as Settings. The files in the `chrome` folder take care of those parts. On macOS, the right-click menu is drawn by the system and should keep its default look.

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. In `about:support`, open the **Profile Folder**.
3. Copy the `chrome` folder into it.
4. Restart Firefox.

If you already have these files in your profile, merge the contents instead of replacing them. To undo, delete the theme files from the `chrome` folder and restart Firefox.

## Telas

O menu do botão direito e as Configurações aparecem com os arquivos opcionais da pasta `chrome`. O tema não muda as cores dos sites: a página mostrada é um exemplo que já é escuro.

### Menu principal

![Menu principal do Firefox](../imagens/firefox-menu.png)

### Menu do botão direito

![Menu do botão direito em uma aba do Firefox](../imagens/firefox-contexto.png)

### Configurações

![Configurações do Firefox](../imagens/firefox-configuracoes.png)
