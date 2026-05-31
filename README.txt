# Finançamigo - Versão JavaScript (Electron)

## 📋 Requisitos

- Node.js (baixe em: https://nodejs.org/)
- NPM (vem com Node.js)

## 🚀 Como instalar e rodar

### 1. Instalar Node.js
Baixe e instale: https://nodejs.org/en/download/

### 2. Extrair os arquivos
Coloque todos os arquivos em uma pasta, ex: `C:\Financamigo`

### 3. Abrir terminal na pasta
- Aperte `Win + R`, digite `cmd`, aperte Enter
- Ou clique com botão direito na pasta → "Abrir no Terminal"

### 4. Instalar dependências
```bash
cd C:\Financamigo
npm install
```

### 5. Rodar o aplicativo
```bash
npm start
```

## 📦 Como criar executável (.exe)

### 1. Instalar electron-builder
```bash
npm install electron-builder --save-dev
```

### 2. Criar o instalador
```bash
npm run build
```

### 3. Instalar
O instalador será criado em `dist/Financamigo Setup.exe`

## 📁 Arquivos do projeto

| Arquivo | Descrição |
|---------|-----------|
| `main.js` | Processo principal do Electron |
| `index.html` | Interface do usuário |
| `renderer.js` | Lógica JavaScript |
| `styles.css` | Estilos visuais |
| `package.json` | Configurações do projeto |

## 💾 Dados
Os dados são salvos automaticamente em:
- Windows: `%APPDATA%/Financamigo/financamigo_dados.json`

## 🎨 Funcionalidades

- ✅ Dashboard com resumo financeiro
- ✅ Cadastro e controle de dívidas
- ✅ Métodos Avalanche e Bola de Neve
- ✅ Ajudante financeiro com análise inteligente
- ✅ Divisão automática do dinheiro
- ✅ Dicas financeiras
- ✅ Dados salvos automaticamente
