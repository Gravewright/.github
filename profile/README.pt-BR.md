# Gravewright

**Seu mundo. Seu grupo. Sua próxima grande sessão.**

[English](https://github.com/Gravewright/.github/blob/main/profile/README.md) · [Português (Brasil)](https://github.com/Gravewright/.github/blob/main/profile/README.pt-BR.md)

O Gravewright é uma mesa virtual universal para campanhas de RPG, gratuita, open
source e hospedada por você. Prepare mapas, reúna o grupo pelo navegador e tenha
tokens, fichas, dados e anotações da campanha em um mundo que você controla.

**[Conheça o Gravewright](https://gravewright.com/pt-br.html)** · [Baixar](https://github.com/Gravewright/gravewright/releases/latest) · [Primeiros passos](https://github.com/Gravewright/gravewright/blob/main/docs/pt-BR/getting-started.md)

### Um lugar para sua campanha

- **Crie a atmosfera.** Prepare mapas e cenas com iluminação, névoa, paredes, áudio e efeitos visuais. Adicione Objetos Inteligentes que respondem a interações ou movimentos.
- **Traga seus personagens.** Use fichas PDF ou um sistema de jogo independente, com personagens conectados aos tokens no tabuleiro.
- **Mantenha o ritmo da sessão.** Role dados, compartilhe anotações, compre cartas e acompanhe o combate sem sair da mesa.
- **Leve a história adiante.** Prepare sessões fora da mesa com diários, missões, relógios, pistas e mapas mentais. Mantenha o histórico dos diários e as anotações da campanha juntos.
- **Deixe a mesa com a sua cara.** Hospede sua instalação e adicione sistemas e módulos pelo Marketplace.

O Gravewright **0.4.1** amplia o Map Builder com salas desenhadas, spray de
objetos, mapas procedurais orgânicos e uma biblioteca top-down com créditos.
O launcher portátil e as integrações opcionais MCP e ComfyUI continuam disponíveis.

### Comece sua primeira mesa

Escolha o ZIP da sua plataforma na [release 0.4.1](https://github.com/Gravewright/gravewright/releases/tag/v0.4.1),
confira o SHA-256 e extraia a pasta completa. Abra o launcher e clique em
**Preparar e iniciar**. Depois, crie sua conta de administrador no navegador.

| Plataforma | Launcher |
| --- | --- |
| Windows x64 | `Gravewright.exe` |
| Linux x64 | `Gravewright.AppImage` |
| macOS Intel / Apple Silicon | `Gravewright.app`, no pacote da sua arquitetura |

O launcher mostra progresso, inicia e para o VTT e oferece logs, verificação,
reparo, idioma, porta e acesso às atualizações. Ferramentas ausentes precisam
de internet na primeira preparação. Configuração, campanhas e ferramentas
ficam dentro da instalação extraída. Mantenha o executável junto do projeto.

O AppImage exige glibc 2.35+ e FUSE. O macOS exige 13.5 ou superior; no Intel,
a preparação também exige as Command Line Tools da Apple. Os pacotes não têm
assinatura e os de macOS ainda não têm notarização. O ZIP Linux completo inclui
o AppImage e os arquivos necessários; o Linux ARM64 ainda não tem pacote gráfico. Veja o
[guia do launcher](https://github.com/Gravewright/gravewright/blob/v0.4.1/docs/pt-BR/launcher.md) e os requisitos de cada plataforma.

Para convidar jogadores pela rede ou internet, revise as configurações de rede
e siga o [guia de hospedagem](https://github.com/Gravewright/gravewright/blob/v0.4.1/docs/pt-BR/deployment.md).

### Disponível: Gravewright 0.4.1 Alpha

- **Desenhe salas e espalhe objetos.** Seis formatos de sala criam chão e paredes editáveis em um arraste, com materiais separados e uma etapa de desfazer. O spray de objetos ajusta quantidade e espaçamento.
- **Gere mapas com formas naturais.** Doze tipos de mapa têm opções por contexto, quantidade de salas limitada à capacidade e cor de fundo personalizável. Cavernas têm túneis diagonais, cidades conectam portas e praças, e florestas distribuem árvores por toda a grade.
- **Organize seu espaço.** Painéis recolhíveis independentes, ajustes essenciais e avançados e modo somente mapa com Tab. Favoritos, imagens recentes, coleções, tamanhos de miniatura e prévias maiores ajudam a escolher materiais.
- **Escolha arte com créditos.** Instale opcionalmente 985 imagens top-down em 22 grupos de 18 fontes, ou importe pacotes declarativos de módulos. Arquivos próprios, famílias e coleções também podem alimentar o gerador procedural.

A arte incluída preserva os autores, arquivos originais e licenças: a maioria é
CC0; Warlock's Gauntlet usa CC BY 3.0 e Omnihunter usa CC BY-SA 3.0. Consulte os
[créditos e avisos completos](https://github.com/Gravewright/gravewright/blob/v0.4.1/THIRD_PARTY_NOTICES.pt-BR.md).
2-Minute Tabletop não está incluído enquanto a autorização está pendente.

[Conheça o editor](https://gravewright.com/pt-br.html#experience) ·
[Guia do Map Builder 0.4.1](https://github.com/Gravewright/gravewright/blob/v0.4.1/docs/pt-BR/map-builder.md) ·
[MCP e ComfyUI](https://github.com/Gravewright/gravewright/blob/v0.4.1/docs/pt-BR/mcp.md)

A migração `0016_mapasset_builder_metadata` preserva tipos, coleções, famílias e
créditos de imagens de módulos importadas para a campanha. Pare o VTT, faça
backup conjunto de `.env`, `data/` e extensões locais e abra o pacote nativo completo
para preparar a atualização. A primeira migração da 0.4.0 ou anterior exige essa
substituição manual; atualizações compatíveis posteriores usam
**Administração → Atualizações**. Recarregue as abas depois. Preserve as
migrações anteriores ao atualizar uma versão mais antiga. O atualizador usa o
ZIP interno; trocar o executável gráfico exige o pacote da plataforma com o
aplicativo fechado. O SDK permanece `1.0.0`.

**[Baixar 0.4.1 e checksums](https://github.com/Gravewright/gravewright/releases/tag/v0.4.1)** ·
[Novidades e migração](https://github.com/Gravewright/gravewright/blob/v0.4.1/docs/releases/0.4.1.md#português) ·
[Atualização e recuperação](https://github.com/Gravewright/gravewright/blob/v0.4.1/docs/pt-BR/upgrading.md) ·
[Guia de uso](https://github.com/Gravewright/gravewright/blob/v0.4.1/docs/pt-BR/user-guide.md)

### Escolha como jogar

Use mapas, tokens, dados, diários e cartas para conduzir a campanha. Com o
**PDF System** incluído, traga uma ficha conhecida, mapeie seus campos e vincule
o personagem a um token. Fichas dedicadas e automações de regras vêm de sistemas
independentes; a cobertura depende do sistema instalado.

Escolha sistemas e módulos pelo
[Marketplace assinado](https://github.com/Gravewright/marketplace) ou use as APIs
documentadas para criar ferramentas para o seu grupo.

O **[Translator 0.1.5](https://github.com/Gravewright/marketplace/releases/tag/gravewright.translator-v0.1.5)**
permite que cada jogador escolha inglês, português brasileiro ou espanhol para a
interface compatível. Inglês é o padrão. Módulos independentes podem usar a mesma
API oficial de tradução; nomes e histórias escritos pelo seu grupo permanecem como vocês criaram.
Esta versão inclui traduções para os novos controles da mesa e do MapBuilder.

### Encontre suas ferramentas

| Projeto | O que leva para sua mesa |
| --- | --- |
| [Gravewright VTT](https://github.com/Gravewright/gravewright) | A mesa virtual, guias de instalação e APIs de integração. |
| [Marketplace](https://github.com/Gravewright/marketplace) | Releases assinadas de módulos e sistemas. |
| [3D Dice](https://github.com/Gravewright/Gravewright-3D-Dice) | Dados 3D para suas rolagens. |
| [Translator](https://github.com/Gravewright/translator) | Localização oficial da interface e API de tradução compartilhada para módulos independentes. |
| [DnD 5e SRD](https://github.com/Gravewright/dnd-srd-5e) | Um pacote de sistema: [0.2.2](https://github.com/Gravewright/dnd-srd-5e/releases/tag/v0.2.2), com regras 2014/SRD 5.1 e 2024/SRD 5.2.1, fichas, compêndios e automações de combate. |
| [Savage Worlds Compatibility Package for Gravewright](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright) | Um pacote de sistema com fichas editáveis de personagens e NPCs, 13 modelos vazios de itens e automações SWADE: [0.1.4](https://github.com/Gravewright/marketplace/releases/tag/gravewright.savage-worlds-v0.1.4). |

O DnD 5e SRD **0.2.2** inclui 317 monstros do SRD 5.1 e 330 do SRD 5.2.1,
além de 2.535 entradas de itens em coleções parciais e licenciadas. No VTT
**0.3.8**, seus 22 pacotes de compêndio aparecem em uma pasta com uma subpasta
por edição, e a iniciativa usa lotes nativos. Esta versão corrige automações
implementadas de CA, PV pela Constituição, itens de proteção e outras
características declaradas do SRD.

Instale o [pacote assinado 0.2.2 pelo Marketplace](https://github.com/Gravewright/marketplace/releases/tag/gravewright.5e-srd-v0.2.2),
ou use o ZIP da release do sistema no instalador local de sistemas. Selecione
**0.2.2** em **Configurações → Extensões** da mesa e recarregue as páginas abertas.
Os VTTs **0.2.3** e **0.3.7** continuam compatíveis, com a lista de compêndios sem
pastas e o fluxo anterior de iniciativa. O conteúdo dos compêndios permanece em
inglês; jogadores podem copiar itens legíveis para fichas editáveis, enquanto
importações para a biblioteca continuam exclusivas do mestre. Cópias existentes
de itens corrigidos podem precisar ser adicionadas novamente pelo compêndio;
veja as [notas da release](https://github.com/Gravewright/dnd-srd-5e/blob/v0.2.2/docs/releases/0.2.2.md#português-brasileiro)
e o [guia de instalação e os limites de automação](https://github.com/Gravewright/dnd-srd-5e/blob/main/README.pt-BR.md).

O pacote gratuito de Savage Worlds não inclui compêndios nem textos do livro.
O guia da **0.1.4** documenta a instalação no **VTT 0.2.3** por **Sistemas** e pelo
Marketplace assinado. Selecione o pacote completo do sistema para a mesa. Fichas,
modelos, arquivos e automações ficam dentro desse sistema; o mestre avança o
combate pela mesa. Escolha ou crie um baralho de ação
nativo em **Extensões → Savage Worlds → Personalizar**, com três estilos originais disponíveis.
A interface oferece inglês, português brasileiro e espanhol pelo Translator oficial.
Veja o [guia de instalação SWADE](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright/blob/main/README.pt-BR.md).

Os guias dos sistemas documentam as versões compatíveis do host; confira-os antes de atualizar um sistema ou o VTT.

### Ajude a preparar a próxima sessão

Conte como o Gravewright funciona na sua mesa, [relate um problema](https://github.com/Gravewright/gravewright/issues)
ou ajude com traduções, acessibilidade e documentação. Desenvolvedores podem
[criar integrações](https://github.com/Gravewright/gravewright/blob/main/docs/pt-BR/api.md)
e [desenvolver módulos](https://github.com/Gravewright/gravewright/blob/main/docs/pt-BR/modules.md).
Consulte o [guia de contribuição](https://github.com/Gravewright/gravewright/blob/main/CONTRIBUTING.pt-BR.md)
e a [política de segurança](https://github.com/Gravewright/gravewright/blob/main/SECURITY.pt-BR.md).

O núcleo usa **GPL-3.0-only** com uma
[permissão para módulos independentes](https://github.com/Gravewright/gravewright/blob/main/LICENSE-EXCEPTION.pt-BR.md).
Módulos escritos de forma independente podem usar qualquer licença, inclusive
proprietária. Cópias e modificações da implementação do núcleo continuam sujeitas
à licença dele. Consulte a [política de licenciamento](https://github.com/Gravewright/gravewright/blob/main/LICENSING.pt-BR.md)
e os [avisos de terceiros](https://github.com/Gravewright/gravewright/blob/main/THIRD_PARTY_NOTICES.pt-BR.md).
