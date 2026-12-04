# Lista de Prospecção — 04/12/2026

**Região:** Barra da Tijuca e Recreio dos Bandeirantes, RJ
**Segmentos:** imobiliárias e corretores autônomos, padrão médio/alto
**Candidatos encontrados:** 0 imobiliárias · 0 corretores (teto: 50 + 50)

> **Aviso de ambiente, antes da lista:** décima rodada seguida sem WebFetch funcional. Testei de
> novo no início desta rodada, com o mesmo domínio de controle das rodadas anteriores
> (`example.com`), e voltou o mesmo erro de sempre: `ENOTFOUND`, "host fails to resolve... when it
> is outside the session's allowed network domains". Mesmo bloqueio relatado nas rodadas de 02/10,
> 09/10, 16/10, 23/10, 30/10, 06/11, 13/11, 20/11 e 27/11. Toda a pesquisa desta rodada rodou só com
> WebSearch (resumos indexados), nunca com leitura direta de página, Instagram, Google Maps/Perfil
> da Empresa ou Biblioteca de Anúncios da Meta. Detalhe completo na seção de Observações.

## Imobiliárias

| # | Nome | Instagram/site | Sinal de presença digital | Sinal de venda (proxy) |
|---|---|---|---|---|

*Nenhuma imobiliária nova passou a barra de sinal nesta rodada, ver "quase entraram" abaixo.*

## Corretores

| # | Nome | Instagram/site | Sinal de presença digital | Sinal de venda (proxy) |
|---|---|---|---|---|

*Nenhum corretor autônomo novo passou a barra de sinal nesta rodada, ver "quase entraram" abaixo.*

## Observações

**Por que ficou zerado:** mesma causa raiz das nove rodadas anteriores. Sem WebFetch, não dá pra
abrir Instagram, Google Maps/Perfil da Empresa, a Biblioteca de Anúncios da Meta nem a página de
uma imobiliária no ZAP/Viva Real pra confirmar nome, atividade recente ou sinal de venda. Esta é a
décima rodada seguida na mesma região: 14 imobiliárias + 4 corretores entraram no total desde
02/10, e zero entrou em seis das últimas sete rodadas (só 1 em 30/10). Esta rodada testou ângulos
ainda não tentados nas nove anteriores (busca por imobiliária com avaliação no Google combinada com
"venda" e o ano, corretor autônomo com CRECI e "chaves entregues", imobiliária boutique com "mais de
X anos" de mercado, corretora autônoma via LinkedIn, página de imobiliária no ZAP via operador
`site:`) e achou um nome novo com sinal possível, mas sem conseguir confirmar (ver abaixo).

**Achado técnico novo desta rodada:** as páginas de imobiliária no ZAP Imóveis (zapimoveis.com.br/
imobiliaria/<id>/) aparecem toda semana nos resultados do WebSearch, mas o resumo nunca traz o nome
da imobiliária, só o endereço, o CRECI ou a nota de avaliação, às vezes inconsistente entre uma
busca e outra (o mesmo ID já apareceu com nota e sem nenhuma avaliação em semanas diferentes). O
nome fica dentro do HTML da página, que só o WebFetch abriria. Isso confirma que essa fonte, hoje a
que mais aparece nas buscas, está completamente fora de alcance sem navegador ou WebFetch: entram
os mesmos IDs de sempre (396531, 528948, 872265, 888735, 581336, 33495, entre outros, já vistos em
rodadas passadas) sem nunca virar um nome que possa entrar na lista.

**Recomendação, repetida e reforçada da nona vez:** esta automação já roda há dez semanas sem
navegador real, mais de dois meses produzindo pouco ou nada, e os nove recados anteriores
(`_memoria/recados/2026-10-02` a `2026-11-27`) ainda estão todos na pasta, sem terem sido tratados.
Rodar com navegador real (Claude in Chrome ou o browser nativo) ou liberar os hosts necessários
(Instagram, Google Maps/Perfil da Empresa, Biblioteca de Anúncios da Meta, zapimoveis.com.br) na
configuração de rede da sessão resolve os dois travamentos que mais aparecem: achar corretores
autônomos (quase só via Instagram) e identificar imobiliárias que já aparecem nas buscas mas sem
nome (ZAP). Continua valendo a decisão em aberto: manter a rotina semanal do jeito que está, pausar
até o ambiente ter navegador real/rede liberada, ou mudar a cadência pra mensal até resolver isso.

**Quase entrou, mas sem confirmação (nome novo desta rodada):**
- Instagram @juhteixeira__, um perfil de corretora que se descreve com "alto luxo, para pessoas
  sofisticadas" em empreendimentos na Barra da Tijuca. Achado só via um espelho de terceiros
  (imginn.com), não o Instagram oficial, porque o WebFetch não abre nem o espelho nem o Instagram.
  Fica registrado como pista pra confirmar direto no Instagram numa rodada futura com navegador ou
  WebFetch liberado, sem precisar buscar de novo.

**Ainda em aberto, sem reavaliação nesta rodada (carregado de 27/11, nenhuma informação nova
buscada):** Matchimob, Infinity Corretora de Imóveis, Gilberto Almeida Imóveis, Ativa Imobiliária,
Horizon Rio, MN Imóveis, Luciana Ferreira Imóveis, Lopes Enjoy Imóveis (RB/FN), MySide, Imovelum
Plataforma Imobiliária e Imóvel Aqui seguem no mesmo estado reportado em 27/11 (ver aquele relatório
para o detalhe de cada um). Mauckner e Construtora Calçada (com a AddBrokers como pista de
corretora de lançamentos) também seguem fora do escopo pelos motivos já registrados em 27/11.

**Checagem de duplicata:** `clientes/` (vazia além do `.gitkeep`, nenhuma imobiliária/corretor
cliente hoje) e `prospeccao/` (só contém a própria pasta `lista-semanal/`, sem pastas de diagnóstico
individual abertas) foram checados. Nenhum nome desta rodada (incluindo @juhteixeira__) é cliente
atual nem já foi diagnosticado em pasta própria. Nomes já avaliados em rodadas anteriores (entrados:
Patrimóvel, Special Residence, EGiovanelli, Privilégio Imóveis, Grupo JTavares, Francisco Campos,
RE/MAX Ocean Eagle, RE/MAX Riserva, Ciganimóveis, Prime Rio Imóveis, Casas Contemporâneas, Realler
Imóveis, Andreata Gestão Imobiliária, Américas Imóveis, Luiz Carlos, Gisely Marques, Ronaldo
Carreiro, José Luiz Leão; descartados ou "quase entraram" sem confirmação: Martins Ferreira Imóveis,
Marcia Ewerton, IMOPAR, Coelho da Fonseca, Brasil Brokers, A+ Boutique, Mm Rio Corretora, Sentineli
e Sobral, Elite Imóveis, Guimarães Assessoria, INC. Imobiliária 01 e 02, Fórmula Imobiliária, ATMA
Imóveis, IMOBELLO, Casa ParKes, Alicson Machado, Imobiliária Alto Padrão na Barra da Tijuca,
RioImob, ABN Corretora de Imóveis, Sol Menezes Imóveis, Sawala Consultoria Imobiliária, Muller
Imóveis RJ, Block Imóveis Recreio, Recreio Imóveis, Barra Olímpica Imobiliária, REMAX Sky/Vix,
Confiart/Confiar Imóveis, Imobiliária Bandeirantes, Podium Imobiliária, Morar Rio, Martinelli
Imóveis, JB Andrade, Julio Bogoricin, Thales Castro, Paulo A. Cruz, Italo Lyra, Fernanda Freitas,
Ronaldo Ivan, Best House Consultoria, Rafael Calixto de Moraes, Rosane Nunes, Jhéssica Soares, Mauro
Maidantchik, Isabelle Simonard Rodrigues dos Santos, Ronaldo Batista da Fonseca, Caroline Rodrigues
Gonçalves, Mahnai Imobiliária e Turismo, Ativa Imobiliária, Horizon Rio, MN Imóveis, Luciana Ferreira
Imóveis, Lopes Enjoy Imóveis RB/FN, Matchimob, Infinity Corretora de Imóveis, Gilberto Almeida
Imóveis, MySide, Imovelum Plataforma Imobiliária, Imóvel Aqui, Mauckner, Construtora Calçada/
AddBrokers, Diego da Silva Pires, Marcone Xavier dos Santos, Perquis Beraldini Junior, Isabelle
Simonard Rodrigues dos Santos, Raphael Brandão Baptista da Silva) não foram reincluídos nesta
rodada. A Imoverso Imobiliária (caso de referência de diagnóstico, set/2026, registrado em
`_contexto/empresa.md`) também não apareceu nesta rodada e continua fora da lista por já ter sido
trabalhada.
