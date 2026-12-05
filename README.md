# 🛒 Lista de Compras

App Android (APK) de lista de mercado com glassmorphism:

- ✔ marcar o que já foi pego, com preço e quantidade por item;
- total do carrinho somando só os itens marcados;
- saldo disponível, quanto sobra e aviso quando passa do saldo;
- **sincronização entre dois celulares**: a lista fica no arquivo `lista.json` da branch `dados` deste repositório;
- **histórico de compras**: "Finalizar compra" guarda data, quem fez, total e itens.

## 📲 Baixar o APK

Vá em **Releases** (coluna da direita do repositório) → versão mais recente → toque no arquivo `Lista-de-Compras-x.y.z.apk`.
O Android vai pedir para permitir a instalação de "fontes desconhecidas" na primeira vez.

Todo commit na `main` que altera o app gera uma nova Release automaticamente (GitHub Actions → *Gerar APK Lista de Compras*).
Também dá para rodar manualmente em **Actions → Gerar APK Lista de Compras → Run workflow**.

## ☁️ Ligar a sincronização (uma vez por celular)

1. No GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. *Repository access*: **Only select repositories** → `lista-de-compras`.
3. *Permissions → Repository permissions → Contents*: **Read and write**.
4. Gere o token e copie (começa com `github_pat_`).
5. No app, toque em **⚙️**, coloque seu nome, cole o token e toque em **Salvar e conectar**.
6. No celular da outra pessoa, faça o passo 5 com **o mesmo token**.

O token fica salvo só dentro do app em cada celular. Ele dá acesso apenas a este repositório.
Quando vencer, gere outro e cole de novo nos dois celulares.

## 🗂️ Onde ficam os dados

- `lista.json` na branch `dados`: a lista atual, o saldo e o histórico de compras.
- Cada alteração vira um commit na branch `dados`, com o nome de quem alterou. Ou seja, o GitHub guarda o histórico completo.
- Se os dois mexerem ao mesmo tempo, o app junta as alterações item a item (vale a mais recente de cada item).
- Sem internet, o app continua funcionando e sincroniza quando a conexão voltar.

## 🧱 Estrutura

```
www/index.html            o app (HTML + CSS + JS, sem dependências)
assets/                   ícone e splash usados no APK
capacitor.config.json     configuração do Capacitor
keystore/debug.keystore   assinatura fixa, para o APK novo atualizar por cima do antigo
.github/workflows/apk.yml build do APK e publicação na Release
```
