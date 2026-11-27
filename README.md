# 🎵 RPG Music Player — Player de Músicas para Mesa de RPG

Player de áudio completo, bonito e funcional para sessões de RPG de mesa. Funciona offline, no GitHub Pages, ou como arquivo local.

![RPG Music Player](https://img.shields.io/badge/RPG-Music%20Player-c9a45c?style=for-the-badge&logo=fa-solid-fa-compact-disc)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Ready-2ea44f?style=for-the-badge&logo=github)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## ✨ Funcionalidades

| Feature | Descrição |
|---------|-----------|
| **Playlist Persistente** | Salva no `localStorage` — suas músicas ficam salvas entre sessões |
| **Pastas Persistentes (File System Access API)** | Selecione uma pasta **uma vez** → o navegador lembra a permissão para sempre |
| **GitHub Pages Ready** | Coloque músicas na pasta `media/` + `manifest.json` → carrega automático no deploy |
| **Categorias Coloridas** | 🌿 Ambiente • ⚔️ Combate • 🔮 Mistério • 🏆 Épico • 📦 Outros |
| **Classificação Automática** | Detecta categoria pelo nome do arquivo |
| **Controles Completos** | Play/Pause, Seek, Volume, Anterior/Próxima, Repeat (playlist/faixa), Shuffle |
| **Fila "Próximas"** | Veja as próximas 5 faixas na lateral |
| **Atalhos de Teclado** | Controle total sem tirar as mãos do teclado |
| **Exportar/Importar Playlist** | Backup em `.json` para levar para outra mesa |
| **Adição por URL** | Cole link direto do áudio (MP3, WAV, OGG, MP4, M4A) |
| **Drag & Drop** | Arraste arquivos pra playlist |
| **Escaneamento Recursivo** | Varre pasta e subpastas automaticamente |
| **Tema Visual RPG** | Estilo "pergaminho/obsidiana" com cores douradas/vermelhas |

---

## 🚀 Como Usar

### Opção 1: GitHub Pages (Recomendado para compartilhar)

1. **Faça fork/clone deste repo**
2. **Coloque suas músicas em `media/`** (`.mp3`, `.wav`, `.ogg`, `.mp4`, `.m4a`, `.flac`, `.aac`)
3. **Edite `media/manifest.json`** com suas faixas (veja formato abaixo)
4. **Ative GitHub Pages** nas configurações do repo (Source: `main` branch / `root`)
5. **Acesse** `https://seu-usuario.github.io/seu-repo/`

### Opção 2: Arquivo Local + Pasta no PC

1. Abra `index.html` no navegador (**precisa servir via HTTP**, não `file://`)
2. Clique em **"Pasta de Músicas"** (botão verde 📁)
3. Escolha sua pasta de músicas no PC
4. Permita o acesso quando o navegador pedir
5. Pronto! Na próxima abertura, clique em "Permitir" no prompt do navegador

### Opção 3: Servidor Local Rápido

```bash
# Na pasta do projeto
python -m http.server 8080
# Abra http://localhost:8080
```

Ou use **VS Code Live Server**: clique direito no `index.html` → "Open with Live Server"

---

## 📁 Estrutura do Projeto

```
rpg-music-player/
├── index.html          # Player principal (arquivo único)
├── media/              # Pasta de músicas (GitHub Pages)
│   ├── manifest.json   # Manifesto das faixas
│   ├── musica1.mp3
│   ├── musica2.mp3
│   └── ...
└── README.md
```

---

## 📝 Formato do `media/manifest.json`

```json
{
  "version": "1.0",
  "description": "Manifest de músicas para RPG Music Player",
  "tracks": [
    {
      "name": "Nome da Faixa",
      "file": "arquivo.mp3",
      "category": "ambiente|combate|misterio|epico|outro",
      "description": "Descrição opcional"
    }
  ]
}
```

**Categorias disponíveis:**
- `ambiente` 🌿 — Taverna, floresta, cidade, dungeon, chuva, fogueira
- `combate` ⚔️ — Batalha, boss, ação intensa, perseguição
- `misterio` 🔮 — Terror, investigação, suspense, oculto
- `epico` 🏆 — Tema principal, vitória, momento climático
- `outro` 📦 — Qualquer outro

---

## ⌨️ Atalhos de Teclado

| Tecla | Ação |
|-------|------|
| `Espaço` | Play / Pause |
| `← / →` | Voltar / Avançar 10s |
| `Shift + ← / →` | Faixa Anterior / Próxima |
| `↑ / ↓` | Volume + / - |
| `M` | Mutar / Desmutar |
| `S` | Embaralhar (Shuffle) |
| `R` | Repetir Playlist |
| `Shift + R` | Repetir Faixa Atual |
| `Delete` | Remover faixa atual |
| `Home` | Primeira faixa |
| `End` | Última faixa |

---

## 🎨 Personalização

### Cores (Tailwind Config no `<head>`)

```javascript
tailwind.config = {
  theme: {
    extend: {
      colors: {
        obsidian: '#0a0a0d',      // Fundo principal
        slateDark: '#121218',     // Painéis
        slatePanel: '#1a1a23',    // Cards
        slateBorder: '#2a2a36',   // Bordas
        matteGold: '#c9a45c',     // Dourado principal
        goldHover: '#dfba70',     // Dourado hover
        bloodCrimson: '#7f1d1d',  // Vermelho sangue
        parchment: '#f2e8d5',     // Pergaminho claro
        parchmentDark: '#e0d1b3'  // Pergaminho escuro
      }
    }
  }
};
```

---

## 🌐 Navegadores Suportados

| Navegador | File System Access API | localStorage | GitHub Pages |
|-----------|------------------------|--------------|--------------|
| Chrome 86+ | ✅ Completo | ✅ | ✅ |
| Edge 86+ | ✅ Completo | ✅ | ✅ |
| Firefox 111+ | ✅ Completo | ✅ | ✅ |
| Safari 15+ | ❌ Não suporta | ✅ | ✅ |
| Mobile Chrome | ✅ Completo | ✅ | ✅ |

> **Nota:** No Safari/Firefox antigos, use a opção "Adicionar Músicas" (upload de arquivos) ou GitHub Pages.

---

## 📦 Deploy no GitHub Pages (Passo a Passo)

1. **Crie um repo no GitHub** (público ou privado)
2. **Faça upload dos arquivos:**
   ```bash
   git clone https://github.com/seu-usuario/seu-repo.git
   cd seu-repo
   # Copie index.html, media/manifest.json e suas músicas para media/
   git add .
   git commit -m "Initial commit: RPG Music Player"
   git push origin main
   ```
3. **Configure GitHub Pages:**
   - Settings → Pages → Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)`
   - Save
4. **Acesse:** `https://seu-usuario.github.io/seu-repo/`
5. **Compartilhe o link** com seus jogadores!

---

## 🔧 Desenvolvimento Local

```bash
# Clone o repo
git clone https://github.com/seu-usuario/seu-repo.git
cd seu-repo

# Sirva localmente
python -m http.server 8080
# ou
npx serve .
# ou VS Code Live Server

# Abra http://localhost:8080
```

---

## 📄 Licença

MIT License — Use livremente para suas mesas de RPG, modifique, compartilhe.

---

## 🙏 Créditos

- **Desenvolvido para** mesas de RPG de mesa (Ordem Paranormal, D&D, CoC, etc.)
- **Ícones:** [Font Awesome 6](https://fontawesome.com/)
- **Fontes:** [Cinzel](https://fonts.google.com/specimen/Cinzel) + [Inter](https://fonts.google.com/specimen/Inter)
- **CSS Framework:** [Tailwind CSS](https://tailwindcss.com/) via CDN

---

**Boa sessão! 🎲🎵**