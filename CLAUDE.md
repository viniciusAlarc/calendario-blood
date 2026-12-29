# Calendário em Blood — Instruções

**Stack:** Blood 0.0.25 (pré-alpha) · Clang 16+ · interface e armazenamento **a decidir** (`PENDENCIAS.md`, P2)

> Guardrails universais e perfil vêm do `~/.claude/CLAUDE.md` (fonte em `~/Documents/IA/`).
> Aqui fica **só** o que depende deste projeto. Em conflito, este arquivo vence.

## O que este sistema é

Aplicativo pessoal de calendário para criar e organizar tarefas. É o **primeiro projeto do Vinícius em Blood**: além de
funcionar, serve para aprender a linguagem.

## Estado atual

Só a base: o esqueleto do `blood new` (`main.blood`, com uma função e um teste) e a estrutura de acompanhamento.
Próximo passo: responder as decisões P2 do `PENDENCIAS.md` e escrever o plano.

## Documentos de referência

| Documento | Quando consultar |
|---|---|
| `PENDENCIAS.md` | **Antes de codar qualquer coisa**: rastreador único do que está aberto (G6) |
| `PROGRESS.md` | O que foi feito e quando (G5) |
| `docs-dev/guias/OPERACAO.md` | Como rodar, testar e compilar |
| skill `blood`, `blood guide list` | Antes de escrever Blood: a linguagem muda entre versões, não escrever de memória |

## Regras técnicas deste projeto

1. **Testes (G4):** `blood test` antes e depois de mexer. Para fechar a entrega: `blood check`, `blood lint` e
   `blood test`. Linha de base em 28/12/2026: 1 teste, passando.
2. **Teste ao lado do código:** `foo.blood` tem o seu `foo_tests.blood`.
3. **Biblioteca pronta antes de código próprio:** conferir `blood guide packages`; pacote entra com `blood pkg add`.
4. **Blood é novidade para o Vinícius:** explicar cada conceito da linguagem na primeira vez que aparecer, de
   preferência comparando com Python.
5. **Repositório público (G13):** nada de segredo, dado pessoal ou nome interno de cliente, nem em exemplo ou teste.
6. **Autorização (G9):** não se aplica enquanto o app for local e de um usuário só. Rever se ganhar servidor ou login.
7. **Atualizar o Blood** pode quebrar o código (não há compatibilidade antes da 1.0): só como entrega própria, lendo
   `blood guide upgrading`.

## Regras de processo deste projeto

- **Ao final de cada entrega:** atualizar `PROGRESS.md`, `docs-dev/painel.json` e, se algo abriu ou fechou,
  `PENDENCIAS.md`.
- **Gate de fechamento:** regra 1 verde e o programa rodado de verdade com `blood run`.
