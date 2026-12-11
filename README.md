<a href="https://onlyascent.pro">
  <img src="./assets/header.svg" alt="Kaio Silva — full stack, pagamentos. Um log de transações: webhook PIX recebido, reenvio ignorado por idempotência, saque enviado." width="100%">
</a>

<br>

Construo produtos web de ponta a ponta, do banco de dados à última animação. Meu foco é o pedaço que ninguém quer errar: **checkout, PIX, webhooks e saldo**.

<br>

### Como eu trabalho com dinheiro

```ts
// regras que não entram em discussão
const amount = 14990;              // centavos, sempre inteiro. float não fecha caixa.
await verifySignature(webhook);    // sem assinatura válida, nada acontece
await once(event.id, settle);      // o mesmo evento chega 3x, o cliente paga 1x
const balance = await server.get(); // o saldo vem do servidor, nunca do front
```

<br>

### Em produção

<table>
  <tr>
    <td width="96" valign="top"><sub><code>2026</code></sub></td>
    <td valign="top">
      <a href="https://onlyascent.pro"><b>ASCENT</b></a> &nbsp;<sub>gateway de pagamentos</sub><br>
      <sub>PIX e cartão numa plataforma só. A landing conta a história de uma venda em seis telas — checkout, QR, conferência, webhook, vendas ao vivo e saque — com WebGL em three.js e animação em GSAP.</sub>
    </td>
  </tr>
</table>

<br>

### Ferramentas

<table>
  <tr>
    <td width="96" valign="top"><sub>front</sub></td>
    <td><code>Next.js</code> <code>React</code> <code>TypeScript</code> <code>three.js</code> <code>GSAP</code></td>
  </tr>
  <tr>
    <td valign="top"><sub>back</sub></td>
    <td><code>Node.js</code> <code>Supabase</code> <code>PostgreSQL</code> <code>Webhooks</code></td>
  </tr>
  <tr>
    <td valign="top"><sub>pagamentos</sub></td>
    <td><code>PIX</code> <code>Cartão</code> <code>Saques</code> <code>Idempotência</code></td>
  </tr>
</table>

<br>

<sub>Server Components por padrão · TypeScript strict · RLS em toda tabela · nenhum <code>any</code></sub>

<br><br>

<a href="https://onlyascent.pro"><code>onlyascent.pro ↗</code></a>
