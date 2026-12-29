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

O Gravewright **0.5** traz mapas hexagonais, mapas dentro de mapas, viagem, mercadores,
baús e saque. A **0.5.2** abre as fichas por HTTP em rede local ou VPN.

### Comece sua primeira mesa

Escolha o ZIP da sua plataforma na [release 0.5.2](https://github.com/Gravewright/gravewright/releases/tag/v0.5.2),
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
[guia do launcher](https://github.com/Gravewright/gravewright/blob/v0.5.2/docs/pt-BR/launcher.md) e os requisitos de cada plataforma.

Para convidar jogadores pela rede ou internet, revise as configurações de rede
e siga o [guia de hospedagem](https://github.com/Gravewright/gravewright/blob/v0.5.2/docs/pt-BR/deployment.md).

### Disponível: Gravewright 0.5.2 Alpha

- **Explore em hexágonos.** Hexágonos verticais ou horizontais nas cenas e no Map Builder, que também gera mapas-múndi com biomas, costas e rios.
- **Vá do mundo à masmorra.** Um mapa pode conter outros, com uma trilha para navegar entre eles, regiões, pontos de interesse e anotações.
- **Viaje.** Mova o grupo por turnos de viagem, guarde o que já foi explorado e role encontros que só o mestre vê.
- **Negocie e saqueie.** Mercadores com preços e dinheiro limitado, baús com itens escondidos e o saque das criaturas caídas, em qualquer sistema.
- **Guarde seus segredos.** O que a névoa manual e a escuridão total escondem não chega mais ao navegador dos jogadores.

O Map Builder continua disponível com desenho de salas, spray de objetos, doze
tipos de mapa procedural e uma biblioteca opcional de 985 imagens top-down de
18 fontes com créditos.

A arte incluída preserva os autores, arquivos originais e licenças: a maioria é
CC0; Warlock's Gauntlet usa CC BY 3.0 e Omnihunter usa CC BY-SA 3.0. Consulte os
[créditos e avisos completos](https://github.com/Gravewright/gravewright/blob/v0.5.2/THIRD_PARTY_NOTICES.pt-BR.md).
2-Minute Tabletop não está incluído enquanto a autorização está pendente.

[Conheça o editor](https://gravewright.com/pt-br.html#map-builder) ·
[Guia do Map Builder](https://github.com/Gravewright/gravewright/blob/v0.5.2/docs/pt-BR/map-builder.md) ·
[MCP e ComfyUI](https://github.com/Gravewright/gravewright/blob/v0.5.2/docs/pt-BR/mcp.md)

Pare o VTT e faça backup conjunto de `.env`, `data/` e extensões locais antes
de atualizar. A partir da 0.4.2, use o aplicativo nativo ou as atualizações
compatíveis em **Administração → Atualizações**. Instalações na 0.4.0 ou anterior
ainda exigem o pacote nativo completo da plataforma. A atualização aplica sozinha
as migrações do banco. Recarregue as abas depois. O atualizador usa o ZIP interno;
trocar o executável gráfico exige o pacote da plataforma com o aplicativo
fechado. O SDK é a `1.4.0`; todos os pacotes do
Marketplace a aceitam.

**[Baixar 0.5.2 e checksums](https://github.com/Gravewright/gravewright/releases/tag/v0.5.2)** ·
[Novidades e migração](https://github.com/Gravewright/gravewright/blob/v0.5.2/docs/releases/0.5.2.md#português) ·
[Atualização e recuperação](https://github.com/Gravewright/gravewright/blob/v0.5.2/docs/pt-BR/upgrading.md) ·
[Guia de uso](https://github.com/Gravewright/gravewright/blob/v0.5.2/docs/pt-BR/user-guide.md)

### Escolha como jogar

Use mapas, tokens, dados, diários e cartas para conduzir a campanha. Com o
**PDF System** incluído, traga uma ficha conhecida, mapeie seus campos e vincule
o personagem a um token. Fichas dedicadas e automações de regras vêm de sistemas
independentes; a cobertura depende do sistema instalado.

Escolha sistemas e módulos pelo
[Marketplace assinado](https://github.com/Gravewright/marketplace) ou use as APIs
documentadas para criar ferramentas para o seu grupo.

O **[Translator 0.2.0](https://github.com/Gravewright/marketplace/releases/tag/gravewright.translator-v0.2.0)**
permite que cada jogador escolha inglês, português brasileiro ou espanhol para a
interface compatível. Inglês é o padrão. Módulos independentes podem usar a mesma
API oficial de tradução; nomes e histórias escritos pelo seu grupo permanecem como vocês criaram.
A versão 0.2.0 cobre a interface da 0.5.2.

### Encontre suas ferramentas

| Projeto | O que leva para sua mesa |
| --- | --- |
| [Gravewright VTT](https://github.com/Gravewright/gravewright) | A mesa virtual, guias de instalação e APIs de integração. |
| [Marketplace](https://github.com/Gravewright/marketplace) | Releases assinadas de módulos e sistemas. |
| [3D Dice](https://github.com/Gravewright/Gravewright-3D-Dice) | Dados 3D para suas rolagens: [0.1.4](https://github.com/Gravewright/marketplace/releases/tag/gravewright-3d-dice-v0.1.4). Rolagens grandes animam até 10 dados, ou 15 com explosões; todos os resultados ficam no chat. |
| [Translator](https://github.com/Gravewright/translator) | Localização oficial da interface e API de tradução compartilhada para módulos independentes. |
| [DnD 5e SRD](https://github.com/Gravewright/dnd-srd-5e) | Um pacote de sistema: [0.3.2](https://github.com/Gravewright/dnd-srd-5e/releases/tag/v0.3.2), com regras 2014/SRD 5.1 e 2024/SRD 5.2.1, criação guiada de personagens, compêndios e automações de combate. Exige o VTT 0.5.0. |
| [Savage Worlds Compatibility Package for Gravewright](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright) | Um pacote gratuito de sistema com fichas de Carta Selvagem, de Extra e de itens, configuração da mesa e automações SWADE. Exige o VTT 0.5.0: [0.2.1](https://github.com/Gravewright/marketplace/releases/tag/gravewright.savage-worlds-v0.2.1). |

O DnD 5e SRD **0.3.2** inclui 317 monstros do SRD 5.1 e 330 do SRD 5.2.1,
além de 2.536 entradas de itens em coleções parciais e licenciadas. Tem
fichas de personagem, monstro e item, monstros com botões de ação, áreas de magia
no mapa e uma ordem de turnos própria. O mestre seleciona as regras de 2014 ou 2024
para a mesa inteira.

Instale o [pacote assinado 0.3.2 pelo Marketplace](https://github.com/Gravewright/marketplace/releases/tag/gravewright.5e-srd-v0.3.2),
ou use o ZIP da release do sistema no instalador local de sistemas. Selecione a
**0.3.2** em **Configurações → Extensões** da mesa, recarregue as páginas abertas e
confira a edição em **Configurações → Sistema → Personalizar**. Esta versão exige o
**VTT 0.5.0 ou mais recente**; o VTT 0.4.6 pode continuar com a 0.3.0. Módulos
de conteúdo precisam aceitar o sistema 0.3.2. Os personagens também podem ser
preenchidos à mão ou montados com itens criados na mesa. Veja as
[notas da versão](https://github.com/Gravewright/dnd-srd-5e/blob/v0.3.2/docs/releases/0.3.2.md#português-brasileiro)
e o [guia de instalação e os limites de automação](https://github.com/Gravewright/dnd-srd-5e/blob/main/README.pt-BR.md).

O pacote gratuito de Savage Worlds não inclui compêndios nem textos do livro. A
**0.2.1** tem fichas de Carta Selvagem, de Extra e de 13 tipos de item, pede
o baralho de ação e as regras na primeira vez que o mestre abre a mesa e mostra
cada Carta de Ação inteira na ordem de turnos. Instale o
[pacote assinado 0.2.1 pelo Marketplace](https://github.com/Gravewright/marketplace/releases/tag/gravewright.savage-worlds-v0.2.1)
e selecione-o para a mesa. Ele exige o **VTT 0.5.0 ou mais recente**; o VTT
0.4.6 pode continuar com a 0.2.0. Veja as [notas da versão](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright/releases/tag/v0.2.1)
e o [guia de instalação](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright/blob/main/README.pt-BR.md).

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
