# Meu agente

Um agente de IA que é teu: tem o nome que tu escolher, aprende como tu trabalha e lembra do que já foi feito. A memória fica numa pasta do teu computador, e não presa a uma conversa.

Funciona no Claude Code (inclusive no aplicativo, sem terminal), no Codex e no Gemini.

## Começar em 3 passos

1. **Descompacta a pasta.** Recebeu o ZIP? Dois cliques nele. (No GitHub: botão verde **Code › Download ZIP**.) Põe a pasta `meu-agente` num lugar fixo, fora da Mesa e fora de pasta que sincroniza com a nuvem (iCloud, Drive, OneDrive). A tua pasta de usuário, a da casinha no Finder, serve.
2. **Abre no Claude.** No aplicativo do Claude, entra na aba **Code** (o ícone `</>`), escolhe a pasta `meu-agente` e abre uma conversa nova. Se o aplicativo perguntar se confia na pasta, confirma.
3. **Diz "oi".** Ele vai perguntar como quer ser chamado, quem tu é e como tu trabalha. Em uns cinco minutos, nasceu.

Ele cria e edita arquivos dentro da pasta dele sem pedir licença a cada um. Apagar, enviar e publicar continuam pedindo.

> Baixa o ZIP em vez de clonar. Numa pasta clonada com Git, o aplicativo pode abrir a conversa numa cópia isolada, e a memória não vai junto.

## O dia a dia

| Tu diz | Ele faz |
|---|---|
| "Bom dia" | Te cumprimenta, já sabendo quem tu é |
| "Vamos trabalhar no cliente X" | Lê o canon do cliente antes de começar |
| O pedido, com objetivo, referência, como quer e o que não pode | Produz |
| "Não gostei disso, faz assim" | Corrige e anota a regra, pra não repetir o erro |
| "Aprovado, pode documentar" | Grava o que foi feito e o que foi decidido, com data. Amanhã ele sabe |
| "Revisa a memória" | Procura regra repetida, decisão velha e nota solta, e só muda com teu OK |
| "Modo apresentação" | Não mostra valor, contrato nem nota privada na tela |

Briefing, PDF, print e transcrição que tu mandar ficam na pasta `material` do cliente. Ele lê, mas não mexe.

**Um assunto, uma conversa.** Terminou, documenta e abre outra. Conversa longa se perde, em qualquer IA.

## O que tem dentro

Depois que ele nasce, a pasta fica assim:

```text
meu-agente/
├── IDENTITY.md     quem ele é
├── SOUL.md         a alma: o jeito e a postura
├── USER.md         quem tu é
├── MEMORY.md       o índice da memória
├── memoria/regras  cada correção tua vira uma regra
└── cerebro/        clientes, projetos, ideias, conhecimento, diário, pessoal e arquivo
```

Tudo é texto. Tu pode abrir, ler e corrigir qualquer arquivo.

**Obsidian (opcional):** instala o [Obsidian](https://obsidian.md), escolhe *Open folder as vault* e aponta pra pasta `cerebro`. É a mesma memória, só que bonita de navegar.

## Atualizar sem perder nada

Quando sair uma versão nova do kit, baixa o ZIP, descompacta (pode ser em Downloads) e diz pro teu agente: "baixei a versão nova do kit em Downloads, atualiza". Ele mostra o que vai trocar e espera teu OK. Troca só os arquivos do kit; nome, jeito, memória, regras e cérebro ficam como estão.

## Privacidade

- Os arquivos que nascem contigo ficam fora do Git por padrão. Se usar Git, não força a inclusão deles.
- As conversas passam pelo serviço de IA que tu usa, com as regras de privacidade dele.
- Ele não envia, publica, apaga nem gasta sem o teu OK, e não grava senha. São instruções, não um cofre: continua conferindo antes de aprovar.
- **Cada pessoa usa a própria conta e a própria pasta.** Conector (e-mail, ClickUp, Drive) é ligado à conta: numa conta dividida, um alcança o que é do outro.

## Equipe

O agente é pessoal. A informação do cliente é da equipe: deixa o canon numa pasta compartilhada, com um dono por cliente, e conta pro teu agente onde ela fica.

## Créditos

Feito por Leonardo Izaguirres. A ideia de alma, identidade e nascimento vem do [OpenClaw](https://github.com/openclaw/openclaw) (MIT), de onde o `SOUL.md` foi adaptado. Licença MIT.
