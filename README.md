# Doca pátio

Formulário diário de docas e pátio, com mensagem pronta para WhatsApp, consolidado mensal em Excel e salvamento automático em uma planilha do Google.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página que o armazém usa |
| `icone.png` | Ícone da tela inicial do celular |
| `codigo-planilha.txt` | Código para colar no Apps Script da planilha |

## 1. Publicar a página

1. Envie estes arquivos para um repositório público (**Add file > Upload files > Commit changes**).
2. Em **Settings > Pages**, escolha **Deploy from a branch**, `main`, `/ (root)` e salve.
3. O endereço será `https://SEUUSUARIO.github.io/NOME-DO-REPOSITORIO/`.

## 2. Criar o banco de dados

1. Crie uma planilha em branco no Google e abra **Extensões > Apps Script**.
2. Apague o que estiver no editor, cole todo o `codigo-planilha.txt` e salve.
3. Escolha a função `configurar`, clique em **Executar** e autorize.
4. Clique em **Implantar > Nova implantação > App da Web**. Em "Executar como", escolha **Eu**. Em "Quem pode acessar", escolha **Qualquer pessoa**.
5. Copie o endereço que termina em `/exec`.
6. O código de acesso está na aba **Acesso** da planilha.

## 3. Conectar os aparelhos

1. Abra a página, toque na faixa do topo e informe o endereço, o código e quem está preenchendo.
2. Toque de novo na faixa e em **Copiar link de acesso** para conectar os outros aparelhos.

## Segurança

- Nunca coloque neste repositório o código de acesso, o link de acesso ou os consolidados.
- Para trocar o código: em **Configurações do projeto > Propriedades do script**, altere `CODIGO` e reconecte os aparelhos.

## Atualizar

- Página: envie o novo `index.html` por cima do antigo.
- Código da planilha: cole a versão nova e use **Implantar > Gerenciar implantações > Editar > Nova versão**. Assim o endereço não muda.
