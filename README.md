# DIO — React com ESBuild

Projeto de exemplo do curso da [Digital Innovation One (DIO)](https://www.dio.me/) que configura uma aplicação React **do zero**, sem Create React App. O objetivo é entender como o **ESBuild** transpila JSX e empacota o código para o navegador de forma rápida e com configuração mínima.

## O que este projeto faz

- Configura um ambiente React manualmente com **ESBuild** como bundler
- Usa o loader `--loader:.js=jsx` para transpilar arquivos `.js` e `.jsx` sem Babel
- Serve a aplicação a partir de `dist/index.html`, que contém o `<div id="root">`
- Renderiza um componente React simples (`App`) na página com `createRoot` (React 19)
- Recarrega a página automaticamente no navegador ao salvar alterações (`--watch` + `EventSource`)
- Expõe scripts `start` e `build` para desenvolvimento e produção

## Estrutura do projeto

```
react-esbuild-example/
├── dist/
│   ├── index.html      # Página HTML com <div id="root"> e live reload
│   └── bundle.js       # Saída do build (gerada pelo ESBuild)
├── src/
│   ├── index.js        # Ponto de entrada — monta o React no DOM
│   └── App.jsx         # Componente principal
├── package.json
└── .prettierrc         # Formatação de código (Prettier)
```

## Tecnologias

| Pacote | Uso |
|--------|-----|
| `react` / `react-dom` | Biblioteca e renderização no DOM |
| `esbuild` | Transpilação de JSX, empacotamento e servidor de desenvolvimento |

## Como começar

### 1. Clonar e instalar dependências

```bash
npm install
```

### 2. Desenvolvimento

```bash
npm start
```

Abra [http://localhost:3000](http://localhost:3000). A página deve exibir **Hello World! Again! With ESBuild! Labubu**.

O ESBuild roda na porta **3000** com `--watch`, recompilando o bundle ao salvar alterações. O `index.html` escuta o endpoint `/esbuild` e recarrega a página automaticamente quando o bundle é atualizado.

### 3. Build de produção

```bash
npm run build
```

Gera `dist/bundle.js` minificado. Para visualizar o build estático, sirva o arquivo `dist/index.html` (por exemplo, com a extensão Live Server do VS Code ou com `npx serve dist`).

## Configuração

A configuração do ESBuild fica nos scripts do `package.json`, sem arquivo de configuração separado.

### Script `build`

```bash
esbuild src/index.js --loader:.js=jsx --bundle --minify --outfile=dist/bundle.js
```

- **Entry:** `src/index.js`
- **Output:** `dist/bundle.js`
- **Loader:** `.js=jsx` — permite JSX em arquivos `.js` e transpila `.jsx` automaticamente
- **Bundle:** `--bundle` — inclui React e dependências no arquivo final
- **Minify:** `--minify` — reduz o tamanho do bundle para produção

### Script `start` (desenvolvimento)

```bash
esbuild src/index.js --loader:.js=jsx --bundle --minify --outfile=dist/bundle.js --serve=3000 --servedir=dist --watch
```

- **`--serve=3000`:** inicia o servidor local na porta **3000**
- **`--servedir=dist`:** serve `index.html` e assets estáticos da pasta `dist/`
- **`--watch`:** recompila o bundle automaticamente ao detectar mudanças nos arquivos

### HTML (`dist/index.html`)

Página base com `<div id="root"></div>`, referência ao bundle e script de live reload:

```html
<script src="./bundle.js"></script>
<script>
  new EventSource('/esbuild').addEventListener('change', () =>
    location.reload(),
  );
</script>
```

O `EventSource` conecta ao servidor do ESBuild e recarrega a página quando o bundle é reconstruído.

## Passo a passo do curso (referência)

<details>
<summary>Como o projeto foi montado do zero</summary>

```bash
git init
npm init -y
npm install --save-dev esbuild react react-dom
```

Arquivos criados:

- `dist/index.html` — página base com `<div id="root"></div>` e live reload via `EventSource`
- `src/App.jsx` — componente React de exemplo
- `src/index.js` — importa o React, o `App` e renderiza na `#root`
- Scripts no `package.json` — comandos do ESBuild para build e desenvolvimento

Scripts no `package.json`:

```json
{
  "scripts": {
    "build": "esbuild src/index.js --loader:.js=jsx --bundle --minify --outfile=dist/bundle.js",
    "start": "esbuild src/index.js --loader:.js=jsx --bundle --minify --outfile=dist/bundle.js --serve=3000 --servedir=dist --watch"
  }
}
```

</details>
