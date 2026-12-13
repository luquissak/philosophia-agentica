# Philosophia Agentica

[English](#english) · [Português](#português)

## English

An experimental multi-agent laboratory for philosophical research, artificial agency, and sociotechnical coordination, powered by Paperclip and Codex.

**Status** — Design stage. This repository contains the research plan and architecture. No agents are running.

Our first experiment asks whether a separate critic helps a reader distinguish an author's argument from the reader's own assumptions. A human selects one passage from [Reflexões do Filósofo](https://reflexoesdofilosofo.blog.br/). The reader reconstructs the argument, the critic challenges one inference, and a human checks both readings against the original. Unresolved disagreements stay in the record.

To run the manual trial, [find a permitted source](docs/source-discovery.md), follow the [research protocol](docs/research-protocol.md) and check the [acceptance criteria](docs/research-protocol.md#acceptance-criteria).

The proposed automated version uses [Paperclip](https://github.com/luquissak/paperclip) to assign work and the local Codex adapter to run each role. See the [MVP roadmap](docs/roadmap.md), [arc42 architecture](docs/architecture.md) and [contributor guidance](AGENTS.md).

## Português

Um laboratório experimental de múltiplos agentes para pesquisa filosófica, agência artificial e coordenação sociotécnica, com Paperclip e Codex.

**Situação** — Em fase de concepção. Este repositório contém o plano de pesquisa e a arquitetura. Nenhum agente está em execução.

Nosso primeiro experimento investiga se a participação de um crítico ajuda o leitor a distinguir o argumento do autor de suas próprias suposições. Uma pessoa seleciona um trecho de [Reflexões do Filósofo](https://reflexoesdofilosofo.blog.br/). O leitor reconstrói o argumento, o crítico questiona uma inferência e uma pessoa confere as duas leituras à luz do original. As divergências em aberto ficam registradas.

Para realizar o experimento manualmente, [selecione uma fonte com uso permitido](docs/source-discovery.md), siga o [protocolo de pesquisa](docs/research-protocol.md) e confira os [critérios de aceitação](docs/research-protocol.md#acceptance-criteria).

Na versão automatizada proposta, o [Paperclip](https://github.com/luquissak/paperclip) distribui as tarefas e o adaptador local do Codex executa cada papel. Consulte o [roteiro do MVP](docs/roadmap.md), a [arquitetura arc42](docs/architecture.md) e as [orientações para colaboradores](AGENTS.md). Os documentos de apoio estão em inglês.
