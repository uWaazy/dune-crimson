# Dune Crimson

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Playnite](https://img.shields.io/badge/Playnite-Desktop-ef4444.svg)](https://playnite.link/)

[English](README.md) · **Português (Brasil)**

![Prévia Dune Crimson — Dark, GTA 6 Vice e Light](Screenshots/preview-showcase.gif)

O **Dune Crimson** é um pacote de temas modernos para o **Playnite (Modo Desktop)**, baseado no [Dune Rev](https://github.com/hugsyf/dune-rev) (fork do [Dune](https://github.com/sakasakiking/Dune) original). Ele entrega **3 variantes independentes** (**Dark**, **GTA 6 Vice** e **Light**), blur nativo em WPF sem precisar de plugins externos de material, um dock flutuante com auto-hide na parte inferior, ícones modernos adaptados a cada paleta e integração nativa com os meus plugins do Playnite ([YGP Playtime Sync](https://github.com/uWaazy/ygp-sync-playnite) e [Backloggd Sync](https://github.com/uWaazy/backloggd-sync-playnite)).

---

## Prévias

### 1. Dune Crimson — Dark (Padrão)
Superfícies escuras com destaques crimson inspirados no [Your Gamer Profile](https://yourgamerprofile.com/).

| Visão Detalhes e GameActivity | Visão Grade e Dock Flutuante |
|---|---|
| ![Dune Crimson Dark - Detalhes](Screenshots/dark-details.png) | ![Dune Crimson Dark - Grade](Screenshots/dark-grid.png) |

| HowLongToBeat e SuccessStory |
|---|
| ![Dune Crimson Dark - HLTB e Conquistas](Screenshots/dark-hltb.png) |

---

### 2. Dune Crimson — GTA 6 Vice
Gradiente diagonal roxo para laranja pôr-do-sol, destaques neon magenta e ícone personalizado no estilo Vice.

| Visão Detalhes | Visão Grade e Dock Flutuante |
|---|---|
| ![Dune Crimson GTA 6 Vice - Detalhes](Screenshots/vice-details.png) | ![Dune Crimson GTA 6 Vice - Grade](Screenshots/vice-grid.png) |

---

### 3. Dune Crimson — Light
Superfícies branco translúcido (frosted), tipografia escura nítida, botões de ação crimson e contraste completo em menus, listas e cartões de plugins.

| Visão Detalhes e Painel de Sincronização | Visão Grade |
|---|---|
| ![Dune Crimson Light - Detalhes](Screenshots/light-details.png) | ![Dune Crimson Light - Grade](Screenshots/light-grid.png) |

---

## Destaques

- **3 Variantes Nativas**: instale os 3 arquivos `.pthm` do pacote ZIP (ou apenas o seu favorito) e alterne quando quiser em **Configurações > Aparência > Tema** — todas as cores continuam 100% editáveis no **ThemeModifier** já com os padrões corretos de cada paleta.
- **Blur Nativo em WPF**: fundo borrado da arte do jogo em toda a janela com intensidade de blur e opacidade configuráveis, sem depender de extensões externas de material.
- **Dock Flutuante com Auto-Hide**: ao colocar a barra lateral do Playnite em **Topo** ou **Inferior**, todos os atalhos e ícones de plugins vão para uma cápsula flutuante centralizada na borda inferior, que recolhe suavemente enquanto você navega e sobe ao aproximar o mouse.
- **Ícones Personalizados por Tema**: controle flat minimalista adaptado a cada paleta (branco no Dark, gradiente pôr-do-sol no GTA 6 Vice, grafite no Light).
- **Coluna Direita Alinhada**: Conquistas, Sincronização e Detalhes sempre alinhados com os cartões de resumo nas visões Detalhes e Grade.
- **Suporte Multilíngue**: acompanha automaticamente o idioma do Playnite (`pt_BR`, `en_US`, `es_ES`, `zh_CN`).

---

## Integrações em Destaque (Meus Plugins)

O Dune Crimson inclui um painel dedicado de **Sincronização** na coluna direita, feito sob medida para as minhas extensões do Playnite:

| Plugin | O que exibe no Dune Crimson | Repositório |
|---|---|---|
| **YGP Playtime Sync** | Status em tempo real (`Sincronizado`, `Na fila`, `Ignorado`), conta conectada e tempo total enviado ao [Your Gamer Profile](https://yourgamerprofile.com/) | [uWaazy/ygp-sync-playnite](https://github.com/uWaazy/ygp-sync-playnite) |
| **Backloggd Sync** | Status do vínculo (`Vinculado`, `Não vinculado`), conta conectada, título correspondente no Backloggd e fila de sincronização | [uWaazy/backloggd-sync-playnite](https://github.com/uWaazy/backloggd-sync-playnite) |

> O painel de Sincronização só aparece quando pelo menos um desses plugins está instalado e conectado, podendo ser ocultado ou deixado compacto no **ThemeModifier**.

---

## Extensões Compatíveis

Todas as extensões são opcionais — cartões, abas e painéis ficam ocultos automaticamente quando a extensão não está instalada ou não possui dados para o jogo selecionado.

| Recurso | Extensão | Repositório |
|---|---|---|
| Sincronização com Your Gamer Profile | **YGP Playtime Sync** | [uWaazy/ygp-sync-playnite](https://github.com/uWaazy/ygp-sync-playnite) |
| Sincronização com Backloggd | **Backloggd Sync** | [uWaazy/backloggd-sync-playnite](https://github.com/uWaazy/backloggd-sync-playnite) |
| Painel de conquistas (desbloqueadas primeiro, depois mais próximas de 100%, clique para abrir) | **SuccessStory** | [Lacro59/playnite-successstory-plugin](https://github.com/Lacro59/playnite-successstory-plugin) |
| Cartão de resumo de conquistas | **Playnite Achievements** | [Add-ons do Playnite](https://playnite.link/addons.html) |
| Histórico de sessões e gráficos de desempenho | **GameActivity** | [Lacro59/playnite-gameactivity-plugin](https://github.com/Lacro59/playnite-gameactivity-plugin) |
| Tempo estimado para zerar | **HowLongToBeat** | [Lacro59/playnite-howlongtobeat-plugin](https://github.com/Lacro59/playnite-howlongtobeat-plugin) |
| Verificação de requisitos de sistema | **SystemChecker** | [Lacro59/playnite-systemchecker-plugin](https://github.com/Lacro59/playnite-systemchecker-plugin) |
| Catálogo e posse de DLCs | **CheckDlc** | [Lacro59/playnite-checkdlc-plugin](https://github.com/Lacro59/playnite-checkdlc-plugin) |
| Idiomas de interface, áudio e legendas | **CheckLocalizations** | [Lacro59/playnite-checklocalizations-plugin](https://github.com/Lacro59/playnite-checklocalizations-plugin) |
| Planos de fundo alternativos | **BackgroundChanger** | [Lacro59/playnite-backgroundchanger-plugin](https://github.com/Lacro59/playnite-backgroundchanger-plugin) |
| Galeria de capturas pessoais | **ScreenshotsVisualizer** | [Lacro59/playnite-screenshotsvisualizer-plugin](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin) |
| Personalização do tema (cores, blur, layout) | **ThemeModifier** | [Lacro59/playnite-thememodifier-plugin](https://github.com/Lacro59/playnite-thememodifier-plugin) |
| Logos e vídeos dos jogos | **Extra Metadata Loader** | [darklinkpower/PlayniteExtensionsCollection](https://github.com/darklinkpower/PlayniteExtensionsCollection) |
| Notícias da Steam e jogadores online | **Steam News and Players Viewer** | [darklinkpower/PlayniteExtensionsCollection](https://github.com/darklinkpower/PlayniteExtensionsCollection) |
| Avaliações da loja Steam | **Review Viewer** | [darklinkpower/PlayniteExtensionsCollection](https://github.com/darklinkpower/PlayniteExtensionsCollection) |
| Seletor de cópias duplicadas | **DuplicateHider** | [Add-ons do Playnite](https://playnite.link/addons.html) |
| Ícones de recursos (controle, co-op, etc.) | **Library Management** | [Add-ons do Playnite](https://playnite.link/addons.html) |
| Favoritos, notas, conclusão e banners | **ThemeExtras** | [Add-ons do Playnite](https://playnite.link/addons.html) |

### Notas de Configuração
- **SuccessStory**: abra **Add-ons > Configurações de extensões > Genéricas > SuccessStory > Aparência**, ative **Enable custom theme integration** e reinicie o Playnite.
- **Dock Flutuante Inferior**: em **Configurações > Aparência > Layout > Posição da barra lateral**, escolha **Topo** (ou **Inferior**).
- **Segoe Fluent Icons**: recomendada no Windows 10 caso algum ícone não apareça ([recursos de design da Microsoft](https://learn.microsoft.com/windows/apps/design/downloads/#fonts)).

---

## Instalação

1. Acesse a [página de Releases](https://github.com/uWaazy/dune-crimson/releases).
2. Baixe o pacote completo **`Dune-Crimson-All-3-Themes.zip`** (com os 3 arquivos `.pthm`) ou qualquer variante individual:
   - `Dune Crimson` (Dark)
   - `Dune Crimson - GTA 6 Vice`
   - `Dune Crimson - Light`
3. Dê duplo clique no(s) arquivo(s) `.pthm` para instalar no Playnite.
4. Em **Configurações > Aparência > Tema Desktop**, escolha a variante desejada e reinicie o Playnite.

---

## Créditos e Licença

- **Dune** por [sakasakiking](https://github.com/sakasakiking/Dune)
- **Dune Rev** por [hugsyf](https://github.com/hugsyf/dune-rev)
- **Dune Crimson** por [uWaazy](https://github.com/uWaazy)

Distribuído sob a [Licença MIT](LICENSE). As extensões de terceiros pertencem aos seus respectivos autores e não são distribuídas com este tema.
