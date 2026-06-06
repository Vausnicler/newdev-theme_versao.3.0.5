# 🎌 New Dev — Tema WordPress para Sites de Anime

> Tema WordPress completo para sites de streaming de anime, com player de vídeo, importador automático, painel do usuário, calendário de lançamentos e muito mais.

![WordPress](https://img.shields.io/badge/WordPress-7.0+-21759B?style=flat-square&logo=wordpress)
![PHP](https://img.shields.io/badge/PHP-8.0+-777BB4?style=flat-square&logo=php)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Version](https://img.shields.io/badge/Version-3.0.5-00d4ff?style=flat-square)
![Author](https://img.shields.io/badge/Author-Vausnicler-a855f7?style=flat-square)

---

## 📸 Screenshots

### 🏠 Home
![Home](screenshots/home.png)

### 📺 Página do Anime
![Página do Anime](screenshots/pagina_o_anime.png)

### 🎬 Player de Episódios
![Player](screenshots/player.png)

### 📁 Catálogo de Animes
![Animes](screenshots/anime.png)

### 🎥 Filmes
![Filmes](screenshots/filmes.png)

### ▶️ Episódios
![Episódios](screenshots/episodios.png)

### 📅 Calendário de Lançamentos
![Calendário](screenshots/calendario.png)

### 👤 Painel do Usuário — Histórico
![Painel Histórico](screenshots/painel_do_usuario_a.png)

### ▶️ Painel do Usuário — Continuar Assistindo
![Painel Continuar](screenshots/painel_do_usuario_b.png)

### ❤️ Painel do Usuário — Favoritos
![Painel Favoritos](screenshots/painel_do_usuario_c.png)

### ⚙️ Painel do Usuário — Configurações
![Painel Configurações](screenshots/painel_do_usuario_d.png)

### 📥 Importador — Lista de Animes
![Importador A](screenshots/painel_importe_a.png)

### 🚀 Importador — Import em Massa
![Importador B](screenshots/painel_importe_b.png)

### 🔍 Importador — Buscar e Importar
![Importador C](screenshots/painel_importe_c.png)

### 📬 Sistema de Contatos
![Contatos](screenshots/contatos.png)

---

## 📋 Índice

- [Visão Geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [APIs Utilizadas](#-apis-utilizadas)
- [Instalação](#-instalação)
- [Estrutura de Arquivos](#-estrutura-de-arquivos)
- [Importador de Animes](#-importador-de-animes)
- [Player de Vídeo](#-player-de-vídeo)
- [Painel do Usuário](#-painel-do-usuário)
- [Calendário de Lançamentos](#-calendário-de-lançamentos)
- [Sistema de Contatos](#-sistema-de-contatos)
- [Personalização](#-personalização)
- [Taxonomias](#-taxonomias)
- [Requisitos](#-requisitos)

---

## 🌟 Visão Geral

O **New Dev** é um tema WordPress desenvolvido do zero para sites de anime, inspirado em plataformas como Crunchyroll e outros grandes portais do segmento. Toda a arquitetura foi projetada para ser **leve, rápida e escalável**, evitando dependência de plugins pesados e priorizando desempenho.

### Características principais

- 🎬 **Player com múltiplas fontes** — VidSrc, 2Embed e VidSrc.me com fallback automático
- 📥 **Importador automático** — busca metadados no AniList e cria episódios em massa
- 👤 **Painel do usuário** — histórico, continuar assistindo e favoritos salvos no banco
- 📅 **Calendário semanal** — lançamentos em tempo real via Jikan/MyAnimeList
- 📬 **Sistema de contatos** — painel admin com gerenciamento de mensagens
- 🌙 **Dark mode nativo** — design moderno com variáveis CSS customizáveis

> ⚠️ **Projeto educacional** — desenvolvido como estudo de como montar uma plataforma estilo Crunchyroll/Netflix com WordPress moderno. Não foi criado para distribuição comercial. O código permanece aberto para aprendizado, melhorias e colaboração da comunidade.

---

## ✨ Funcionalidades

### 🏠 Home
- **Hero dinâmico** com banner do anime mais recente e busca ao vivo
- **Episódios Recentes** — grade com os últimos episódios adicionados (máx. 5 no mobile)
- **Mais Assistidos** — ranking por visualizações
- **Adicionados Recentemente** — animes novos no catálogo
- **Top 10** — ranking com badges completos: gêneros, tipo, ano, episódios, nota e estúdio
- **Sidebar Populares** — lista com views, nota e quantidade de eps
- **Sidebar Gêneros** — lista filtrada, só exibe gêneros com pelo menos 1 anime
- **Opacidade do hero ajustável** — botão flutuante 🖼️ para o usuário personalizar via localStorage

### 🎬 Player de Episódios
- **3 fontes de vídeo** com troca em um clique: VidSrc, 2Embed e VidSrc.me
- **Busca automática de TMDB ID** via AniList → ani.zip para montar o embed
- **Lista de episódios como acordeão** — fechada por padrão, abre ao clicar
- **Navegação entre episódios** com botões Anterior / Próximo
- **Badge "Dub disponível"** quando o episódio possui versão dublada
- **Breadcrumb e título atualizados** ao trocar de episódio pela lista
- **Tracking de progresso** — salva automaticamente no banco do usuário logado (a cada 60s e ao sair)

### 📺 Página do Anime
- **Banner e capa** com informações completas: nota, episódios, ano, estúdio, gêneros
- **Grade de episódios paginada** — 50 por grupo (1–50, 51–100...) com setas de navegação
- **Episódios assistidos marcados em verde** (✓) para usuários logados
- **Seletor LEG/DUB** — aparece automaticamente quando o anime tem os dois tipos
- **Botão Favoritar** — coração vazio/cheio vermelho, salvo no banco por usuário
- **Sinopse com "Ler mais"** — truncada por padrão, expansível

### 🔍 Busca
- **Busca ao vivo** no header — resultados em tempo real com capa, nota e gêneros
- **Busca por letra** (A–Z) nas páginas de arquivo
- **Filtros de ordenação** — Mais Recentes, Melhor Avaliados, Mais Assistidos, A→Z

### 📁 Arquivo de Animes
- Paginação com filtros e sidebar
- Busca ao vivo exclusiva por seção (Animes, Filmes)
- Sidebar com Populares (views + nota + eps) e todos os Gêneros

### 🎥 Filmes
- Página dedicada em `/tipo/filme/`
- Grid de filmes com busca ao vivo filtrada apenas por filmes
- Badges com gêneros, nota e ano

---

## 🔌 APIs Utilizadas

Todas as APIs são **públicas e gratuitas**, sem necessidade de chave de autenticação.

| API | Endpoint | Uso |
|-----|----------|-----|
| **AniList GraphQL** | `graphql.anilist.co` | Metadados completos: título, sinopse, capa, banner, nota, gêneros, estúdio, ano, formato |
| **ani.zip** | `api.ani.zip/mappings` | Converte AniList ID → TMDB ID, IMDB ID, TVDB ID |
| **Jikan v4** | `api.jikan.moe/v4` | Fallback para MAL ID e calendário semanal de lançamentos |
| **VidSrc** | `vidsrc.to/embed/tv/{tmdb}/{s}/{ep}` | Embed de vídeo principal |
| **2Embed** | `2embed.cc/embed/tv` | Fonte alternativa de vídeo |
| **VidSrc.me** | `vidsrc.me/embed/tv` | Terceira fonte de vídeo |

### Fluxo de dados do player

```
Nome do Anime
    ↓
AniList GraphQL → anilist_id + metadados
    ↓
ani.zip → tmdb_id
    ↓
VidSrc → vidsrc.to/embed/tv/{tmdb_id}/{season}/{ep}
```

---

## 🚀 Instalação

### Requisitos
- WordPress 6.0+
- PHP 8.0+
- MySQL 5.7+

### Passos

1. Faça o download do arquivo `newdev-theme-final.zip`
2. No painel WordPress: **Aparência → Temas → Adicionar → Enviar arquivo de tema**
3. Selecione o arquivo ZIP e clique em **Instalar agora**
4. Clique em **Ativar**

### Configuração inicial

Após ativar, acesse **Aparência → Personalizar → Hero — Background** para configurar a opacidade do banner inicial.

Crie as seguintes páginas com seus respectivos templates:

| Página | Template |
|--------|----------|
| Minha Conta | `Minha Conta` |
| Contato | `Contato` |
| Calendário | `Calendário de Lançamentos` |

---

## 📁 Estrutura de Arquivos

```
newdev-theme/
├── README.md
├── screenshot.png             # Screenshot do tema
├── style.css                  # Estilos globais com variáveis CSS
├── functions.php              # Core: CPTs, taxonomias, AJAX handlers, user data
├── index.php                  # Home: hero, eps recentes, top 10, mais assistidos
├── single-anime.php           # Página do anime: info, grade de eps, favoritar
├── single-episodio.php        # Player: VidSrc, lista eps acordeão, tracking
├── archive-anime.php          # Arquivo: listagem, filtros, busca ao vivo, sidebar
├── taxonomy.php               # Taxonomia (filmes, gêneros): busca ao vivo
├── archive-episodio.php       # Arquivo de episódios
├── search.php                 # Resultados de busca
├── header.php                 # Cabeçalho com nav e busca ao vivo
├── footer.php                 # Rodapé
├── 404.php                    # Página não encontrada
├── js/
│   └── main.js                # JavaScript global
└── inc/
    ├── anime-meta-api.php     # REST API: GET /wp-json/v1/anime?nome=
    ├── importador.php         # Admin: 3 subpáginas de importação
    ├── contatos.php           # Admin: sistema de contatos com painel
    ├── widgets.php            # Widgets customizados
    └── page-templates/
        ├── page-minha-conta.php    # Painel do usuário
        ├── page-contato.php        # Formulário de contato
        ├── page-calendario.php     # Calendário de lançamentos
        ├── page-sobre.php          # Sobre o site
        ├── page-privacidade.php    # Política de privacidade
        ├── page-termos.php         # Termos de uso
        └── page-dmca.php           # DMCA
```

---

## 📥 Importador de Animes

Disponível no painel admin em **📥 Importar Animes** com três modos:

### 📋 Importar Animes — lista em lote
Cole vários nomes (um por linha) e importe em sequência. O sistema busca no AniList, cria o post do anime e gera todos os episódios automaticamente.

### 🚀 Import em Massa
Importa múltiplos animes com **LEG e DUB já configurados**:
- Checkboxes para Legendado 🇧🇷 e Dublado 🎙️ (ambos marcados por padrão)
- Campo de quantidade separado para cada tipo (0 = usa total do AniList)
- Log colorido em tempo real com progresso
- Botão ⏹ Parar a qualquer momento
- 1 segundo entre cada anime para respeitar o rate limit do AniList

### 🔍 Buscar e Importar — individual
Busca com **confirmação visual** antes de importar:
1. Digite o nome → clica Buscar (ou Enter)
2. Card visual com: banner, capa, título, badges (gêneros, formato, ano, eps, nota, estúdio, IDs)
3. Indicação se o anime **já existe** no WordPress com link direto
4. Configure LEG/DUB e quantidade
5. Clica **Confirmar e Importar**
6. Botão 🔵 AniList para consultar o nome correto

### Lógica de importação
- **Um post por episódio** — LEG e DUB convivem no mesmo post (`ep_tem_dub`)
- **Anti-duplicata** — verifica `ep_anime_id + ep_numero` antes de criar
- **Tradução automática de gêneros** — converte inglês (AniList) para português
- **Tradução de tipos** — `TV_SHORT → TV Curto`, `MOVIE → Filme`, etc.

---

## 🎮 Player de Vídeo

### REST API interna

```
GET /wp-json/v1/anime?nome=Naruto
```

**Retorna:**
```json
{
  "anilist_id": 20,
  "mal_id": 20,
  "tmdb_id": 46260,
  "titulo": "Naruto",
  "total_eps": 220,
  "formato": "TV"
}
```

Cache de 12 horas via WordPress transients.
Flush: `GET /wp-json/v1/anime/flush` (requer admin).

### Fontes de embed

| Fonte | Série | Filme |
|-------|-------|-------|
| VidSrc | `/embed/tv/{tmdb}/{s}/{ep}` | `/embed/movie/{tmdb}` |
| 2Embed | `/embed/tv?id={tmdb}&s={s}&e={ep}` | `/embed/movie/{tmdb}` |
| VidSrc.me | `/embed/tv?tmdb={tmdb}&s={s}&e={ep}` | `/embed/movie?tmdb={tmdb}` |

> ⚠️ **Publicidade:** As fontes de embed exibem anúncios ao iniciar o vídeo. Recomenda-se o uBlock Origin para melhor experiência.

---

## 👤 Painel do Usuário

Acessível em `/minha-conta/` com 4 abas:

### 📋 Histórico
- Cards com capa, título, episódio e data
- Exibe 10 por vez com botão **"Ver mais"** (sem reload)
- Botão remover por item e **Limpar Histórico** geral

### ▶️ Continuar
- Filtra episódios com progresso entre 1% e 95%
- Um card por anime com barra de progresso e porcentagem

### ❤️ Favoritos
- Grid com capas, botão × para remover
- Sincronizado com o ♡ nas páginas dos animes

### ⚙️ Configurações
- Alterar nome, e-mail e senha

### Isolamento por usuário
Dados salvos em **usermeta do WordPress** por `user_id` — completamente isolados entre usuários.

```
wp_usermeta
├── nd_hist  → array de até 200 entradas
└── nd_favs  → array de anime IDs
```

---

## 📅 Calendário de Lançamentos

Disponível em `/calendario/` com dados via **Jikan API v4**:

- Grade semanal Domingo → Sábado
- **Dia atual detectado pelo navegador do usuário** (respeita o fuso horário local)
- Horários em Asia/Tokyo (padrão da indústria)
- Cards com capa, nota, gêneros, eps e horário

---

## 📬 Sistema de Contatos

Painel admin em **📬 Contatos** com 4 submenus: Todas · Pendentes · Respondidas · Spam

### Funcionalidades admin
- Badge de notificação no menu com mensagens não lidas
- Tabela com badge **NOVO** para não lidas
- 4 status: Novo 🔴 / Em análise 🟡 / Respondida ✅ / Spam 🚫
- Botão **↩️ Responder por e-mail** pré-preenchido
- Estatísticas no topo

### Formulário no site
- AJAX sem reload
- Honeypot anti-spam
- Rate limit: 3 mensagens por IP por hora
- Notificação por e-mail para o admin

### Banco de dados
```sql
wp_nd_contatos (id, nome, email, assunto, mensagem, ip, status, lida, data_envio)
```

---

## 🎨 Personalização

### Customizer WordPress
**Aparência → Personalizar → Hero — Background**
- Checkbox liga/desliga o fundo
- Slider de opacidade 5%–100% (padrão: 35%)
- Preview em tempo real

### Variáveis CSS
```css
:root {
  --accent:       #00d4ff;   /* Ciano principal */
  --accent2:      #a855f7;   /* Roxo secundário */
  --bg:           #0d0f1a;   /* Fundo principal */
  --bg2:          #111827;   /* Cards */
  --bg3:          #1f2937;   /* Inputs */
  --text:         #e0e0f0;   /* Texto principal */
  --text2:        #9ca3af;   /* Texto secundário */
  --gold:         #f59e0b;   /* Estrelas de avaliação */
  --font:         'Outfit', sans-serif;
  --hero-opacity: 0.35;
}
```

---

## 🏷️ Taxonomias

### Tipos
`TV` · `Filme` · `OVA` · `ONA` · `Especial` · `Música` · `TV Curto` · `TV Especial`

### Gêneros (em português)
`Ação` · `Aventura` · `Artes Marciais` · `Comédia` · `Drama` · `Ecchi` · `Escolar` · `Esportes` · `Fantasia` · `Ficção Científica` · `Gore` · `Horror` · `Mahou Shoujo` · `Mecha` · `Militar` · `Mistério` · `Música` · `Psicológico` · `Romance` · `Shounen` · `Slice of Life` · `Sobrenatural` · `Super Poder` · `Thriller`

### Custom Post Types

| CPT | URL | Descrição |
|-----|-----|-----------|
| `anime` | `/assistir/{slug}/` | Posts de anime |
| `episodio` | `/episodio/{slug}/` | Posts de episódio |

---

## ⚙️ Requisitos

| Item | Versão mínima |
|------|---------------|
| WordPress | 6.0+ |
| PHP | 8.0+ |
| MySQL | 5.7+ |

**Dependências externas (CDN):**
- Font Awesome 6
- Google Fonts — Outfit

---

## 🔒 Segurança

- Inputs sanitizados com funções nativas do WordPress
- Nonces em todas as requisições AJAX
- Verificação de permissões em endpoints admin
- Rate limiting no formulário de contato
- Honeypot anti-spam
- `ABSPATH` check em todos os arquivos PHP

---

## 🙏 Créditos

- [AniList](https://anilist.co) — API de metadados
- [ani.zip](https://ani.zip) — Mapeamento de IDs
- [Jikan](https://jikan.moe) — API não oficial do MyAnimeList
- [VidSrc](https://vidsrc.to) / [2Embed](https://2embed.cc) / [VidSrc.me](https://vidsrc.me) — Embeds de vídeo
- [Font Awesome](https://fontawesome.com) — Ícones
- [WordPress](https://wordpress.org) — CMS base

---

*Desenvolvido com ❤️ por [Vausnicler](https://vausnicler.dev) para a comunidade de anime brasileira*
