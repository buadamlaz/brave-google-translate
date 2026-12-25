![Clique com o botão direito e traduza a página inteira. Tradução de páginas completas com o Google para o Brave.](screenshots/hero.png)

# Google Tradutor para o navegador Brave

[English](README.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (Brasil)**

**Clique com o botão direito em qualquer página no Brave e traduza tudo com o Google Tradutor.** A página fica onde está: mesmo endereço, mesmo layout, mesmo login. Só o idioma muda.

**[Baixar](https://github.com/buadamlaz/brave-google-translate/releases)** · [Instalação](#install) · [Privacidade](#privacy)

Esta é uma versão modificada da [extensão oficial do Google Tradutor](https://chromewebstore.google.com/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb) (baseada na versão 2.0.18). A extensão oficial deixa a tradução de páginas para o tradutor integrado do Chrome, que o Brave substitui pelo próprio Brave Translate. Esta versão adiciona à extensão a tradução de páginas inteiras com o Google.

## Traduza a página inteira

**1. Clique com o botão direito em uma área vazia e escolha *Translate page with Google*.**

![Menu do botão direito com a opção Translate page with Google destacada](screenshots/right-click-menu.png)

**2. A página é traduzida ali mesmo.** Os links continuam funcionando, mesmo quando a ordem das palavras muda.

| Antes | Depois |
|---|---|
| ![Página em espanhol antes da tradução](screenshots/page-original.png) | ![A mesma página traduzida para o inglês](screenshots/page-translated.png) |

**3. Continue rolando.** O restante é traduzido conforme você avança, então em páginas longas dá para começar a ler sem esperar.

**4. Quer o original?** Clique em *Show original* no canto e o texto volta a ser como era.

Também funciona com:

- **Conteúdo carregado depois,** como novos comentários ou feeds infinitos.
- **Páginas em que você fez login.** Nada é aberto por meio de um site intermediário.
- **Código e campos de texto.** Eles não são alterados, então seus rascunhos e os exemplos de código ficam intactos.

<sub>As capturas das páginas são reais. O menu do botão direito é um desenho ilustrativo. As opções de menu que adicionamos existem apenas em inglês e turco.</sub>

## Traduza o texto selecionado

Selecione um texto, clique com o botão direito e escolha *Translate selected text*. O ícone que aparecia a cada seleção foi removido, e o balão agora aceita até 1.000 caracteres em vez de 250. Textos mais longos são abertos no Google Tradutor.

| Texto selecionado | Janela da barra de ferramentas |
|---|---|
| ![Balão de tradução ao lado do texto selecionado](screenshots/selection.png) | ![Janela da barra de ferramentas com uma tradução](screenshots/popup.png) |

<a name="privacy"></a>
## Mudanças de privacidade

Não encontramos ferramentas de análise nem rastreamento de anúncios na extensão oficial, mas ela compartilhava mais do que uma tradução exige. Removemos o seguinte:

| Extensão oficial | Esta versão |
|---|---|
| As solicitações do balão e de áudio revelam em qual site você está | São enviadas em segundo plano, sem o nome do site |
| As traduções na janela da barra enviam um cookie do Google (`NID`) | Nenhum cookie é enviado |
| Clicar no ícone da extensão envia o texto selecionado na hora | O texto só é colocado na caixa; nada é enviado até você pressionar Enter |
| A fonte da janela e o ícone de fechar são carregados do Google | Não são mais baixados |

Verificamos isso gravando as solicitações de rede da extensão no Brave. Ao navegar, digitar e selecionar texto, nada foi enviado.

**O que o Google ainda recebe:** o texto que você traduz, seu endereço IP e o fato de que a solicitação vem de uma extensão. Quando uma aba do Google Tradutor é aberta, valem os cookies normais do Google. Não traduza senhas, páginas de banco nem mensagens privadas.

<a name="install"></a>
## Instalação

1. Baixe o zip em [Releases](https://github.com/buadamlaz/brave-google-translate/releases) e extraia para uma pasta permanente.
2. Abra `brave://extensions` e ative o **Modo do desenvolvedor** (Developer mode).
3. Clique em **Carregar sem compactação** (Load unpacked) e selecione a pasta que contém `manifest.json`.
4. Desative a extensão oficial do Google Tradutor, se ela estiver instalada.
5. Abra as opções da extensão, escolha seu idioma e salve.
6. Recarregue as abas que já estavam abertas.

Não há atualizações automáticas. Para atualizar, substitua os arquivos e clique no ícone de recarregar em `brave://extensions`.

### Opcional: ocultar a opção de tradução do próprio Brave (Windows)

Ela pode continuar no menu mesmo com o Brave Translate desativado nas configurações. Execute isto no PowerShell **como administrador**:

```powershell
reg add "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /t REG_DWORD /d 0 /f
```

Depois abra `brave://policy` e clique no botão para recarregar as políticas (Reload policies). O Brave pode informar que o navegador é gerenciado pela sua organização; o motivo é esta política. Para desfazer:

```powershell
reg delete "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /f
```

## Limitações conhecidas

- Textos dentro de imagens, quadros incorporados (iframes) e páginas `brave://` não são traduzidos.
- Cada nova página precisa ser traduzida novamente pelo menu.
- A tradução de páginas usa um endereço gratuito do Google, sem garantias. Se aparecer `HTTP 429`, espere um pouco e clique em *Try again*.

## Código-fonte e licença

O código que escrevemos é aberto sob a [Licença MIT](LICENSE): `sayfa_cevir.js` (tradução de páginas), `sayfa_arka.js` (menu e solicitações em segundo plano) e nossas alterações em outros arquivos. Os blocos novos adicionados aos arquivos originais estão marcados com `EK`.

**A Licença MIT não cobre os arquivos do Google.** O restante do código, os ícones e o nome Google Translate pertencem à Google LLC. Não encontramos nenhuma licença de código aberto no pacote oficial.
