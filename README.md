# Simulado POP-00 RV09

Simulado interativo baseado no procedimento **POP-00 - Tarefas e Requisitos Básicos para Execução**, revisão 09.

## Conteúdo

- Simulado com 30 questões por rodada, selecionadas aleatoriamente de um banco maior
- Ordem das questões diferente em cada nova rodada
- Opção para trocar a questão atual antes de responder
- Placar e gabarito completo da rodada ao final
- Sabatina rápida com perguntas aleatórias, respostas e placar de autoavaliação
- Roteiro curto para avaliação oral

## Executar localmente

Com Python instalado:

```bash
python -m http.server 4173
```

Depois acesse `http://localhost:4173`.

## Deploy na Vercel

1. Envie este diretório para um repositório no GitHub.
2. Importe o repositório na Vercel.
3. Configure o projeto como **Other**.
4. Mantenha o diretório raiz como `./`.
5. Como o projeto não possui etapa de build, use **Build Command** vazio ou `None`.
6. A saída pode ser publicada a partir do diretório raiz.

O arquivo [index.html](./index.html) é a entrada principal da aplicação.
