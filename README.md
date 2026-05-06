# StudyCal — Como gerar o APK

## Passo a passo (tudo pelo celular, grátis)

### 1. Crie uma conta no GitHub
Acesse https://github.com e crie uma conta gratuita.

### 2. Crie um repositório novo
- Clique em "New repository"
- Nome: `studycal`
- Marque "Public"
- Clique em "Create repository"

### 3. Faça upload dos arquivos
No repositório, clique em "uploading an existing file" e suba:
- `src/index.html`
- `package.json`
- `capacitor.config.json`
- `.github/workflows/build-apk.yml`

**Importante:** o arquivo `.github/workflows/build-apk.yml` precisa estar nessa estrutura de pastas exata.

### 4. Aguarde o build
- Vá em "Actions" no repositório
- Você verá o workflow "Build APK" rodando (leva ~5 minutos)
- Quando terminar, clique nele

### 5. Baixe o APK
- Na seção "Artifacts", clique em "StudyCal-debug"
- Baixe o arquivo zip
- Extraia o `app-debug.apk`

### 6. Instale no celular
- Vá em Configurações → Segurança → Instalar apps desconhecidos
- Abra o arquivo APK e instale

## Observações
- O APK gerado é "debug" (sem assinatura) — funciona normalmente para uso pessoal
- A cada atualização do código, o GitHub Actions gera um novo APK automaticamente
- O app funciona offline exceto pela chamada da IA (precisa de internet para gerar o calendário)
