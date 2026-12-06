# RYVO — conversas com mais privacidade

RYVO é um aplicativo de mensagens autoral, em **piloto restrito**. O perfil é local, sem telefone, e-mail ou senha. As versões para navegador e Android estão em validação.

![RYVO — tela de conversa no desktop e no celular](assets/ryvo-case-ryvo-1-1.jpg)

## O desafio

Criar uma conversa simples e direta, que funcione igual no navegador e no celular, sem pedir dados pessoais para começar.

## O que eu fiz

Experiência, interface e código no mesmo projeto:

- **Interface** — fluxo de conversas desenhado para ser limpo: lista, mensagens e resposta
- **Web** — React e TypeScript
- **Servidor** — Node, com notificações push
- **Android** — o mesmo app empacotado com Capacitor

```mermaid
flowchart LR
  W[App web<br/>React + TypeScript] --> S[Servidor Node]
  A[App Android<br/>Capacitor] --> S
  S --> P[Notificações push]
```

![RYVO — outras telas](assets/ryvo-case-ryvo-2-2.jpg)

## Estado

Piloto restrito, em uso real e em evolução. **Full stack · Interface · Android**

---

O código do RYVO é privado. Este repositório é só o estudo de caso.
Mais projetos e contato em **[joaogalvi.tech](https://joaogalvi.tech)**.

<sub>As telas usam contatos e mensagens fictícios.</sub>
