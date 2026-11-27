# Lista de Prospecção — 27/11/2026

**Região:** Barra da Tijuca e Recreio dos Bandeirantes, RJ
**Segmentos:** imobiliárias e corretores autônomos, padrão médio/alto
**Candidatos encontrados:** 0 imobiliárias · 0 corretores (teto: 50 + 50)

> **Aviso de ambiente, antes da lista:** nona rodada seguida sem WebFetch funcional. Testei de novo
> no início desta rodada, com o mesmo domínio de controle das rodadas anteriores (`example.com`), e
> voltou `ENOTFOUND` — "host fails to resolve... when it is outside the session's allowed network
> domains" — na proxy de rede desta sessão. Mesmo bloqueio relatado nas rodadas de 02/10, 09/10,
> 16/10, 23/10, 30/10, 06/11, 13/11 e 20/11. Toda a pesquisa desta rodada rodou só com WebSearch
> (resumos indexados), nunca com leitura direta de página, Instagram, Google Maps/Perfil da Empresa
> ou Biblioteca de Anúncios da Meta. Detalhe completo na seção de Observações.

## Imobiliárias

| # | Nome | Instagram/site | Sinal de presença digital | Sinal de venda (proxy) |
|---|---|---|---|---|

*Nenhuma imobiliária nova passou a barra de sinal nesta rodada — ver "quase entraram" abaixo.*

## Corretores

| # | Nome | Instagram/site | Sinal de presença digital | Sinal de venda (proxy) |
|---|---|---|---|---|

*Nenhum corretor autônomo novo passou a barra de sinal nesta rodada — ver "quase entraram" abaixo.*

## Observações

**Por que ficou zerado:** mesma causa-raiz das oito rodadas anteriores — sem WebFetch, não dá pra
abrir Instagram, Google Maps/Perfil da Empresa ou a Biblioteca de Anúncios da Meta pra confirmar
atividade recente (postou nas últimas 2 semanas), avaliação ou posts de venda. Esta é a nona rodada
seguida na mesma região: 14 imobiliárias + 4 corretores entraram no total desde 02/10, e zero entrou
nas quatro últimas rodadas (23/10 em diante, com exceção de 1 em 30/10). Esta rodada testou ângulos
de busca ainda não tentados nas oito anteriores (busca direta por perfil de Instagram de corretora
via operador `site:`, "chaves entregues"/"contrato fechado" combinado com Instagram e corretor,
imobiliária boutique de alto padrão na Barra, premiação/homenagem do setor em 2026, inauguração de
imobiliária nova em 2026, avaliações do Google citando venda de imóvel, nome específico "Calçada"
achado em rodada anterior como pista) e achou alguns nomes novos (ver abaixo), mas nenhum teve ao
mesmo tempo presença digital própria confirmada **e** sinal de venda confiável em padrão médio/alto
confirmado de forma independente — a combinação que a skill exige pra entrar na lista. Um ponto
notável desta rodada: a busca por `site:instagram.com` não retornou nenhum perfil do Instagram —
sinal de que o buscador usado pelo WebSearch não indexa bem (ou não indexa) conteúdo do Instagram,
o que reforça que corretores autônomos (cuja presença é quase só via Instagram) ficam
estruturalmente fora do alcance desta automação sem navegador real.

**Recomendação, repetida (e reforçada) das oito rodadas passadas:** esta automação já roda há nove
semanas sem navegador real — mais de dois meses produzindo pouco ou nada. O volume foi de 14
candidatos (02/10) pra zero ou quase zero nas últimas seis rodadas. Rodar com navegador real (Claude
in Chrome ou o browser nativo) ou liberar os hosts necessários (Instagram, Google Maps/Perfil da
Empresa, Biblioteca de Anúncios da Meta) na configuração de rede da sessão eleva bastante o volume e
a confiança dos sinais — principalmente pra achar corretores autônomos, que praticamente só aparecem
via Instagram/hashtag, não via busca textual indexada (que, como visto acima, nem indexa bem o
Instagram). Continua valendo uma decisão sua: manter a rotina semanal do jeito que está (produzindo
pouco ou nada, rodada após rodada, há mais de dois meses), pausar até o ambiente ter navegador
real/rede liberada, ou mudar a cadência pra mensal até resolver o ambiente.

**Quase entraram, mas faltou sinal ou confiança (nomes novos desta rodada, não repete nomes já
avaliados nas rodadas de 02/10 a 20/11, entrados ou descartados):**

*Imobiliárias:* nenhum nome novo qualificou como "quase entrou" dentro do escopo (segmento
imobiliária/corretor, região Barra da Tijuca/Recreio). Dois nomes apareceram nas buscas mas ficam de
fora por não serem o tipo de negócio certo ou por estarem fora da região:
- Mauckner — se apresenta como imobiliária boutique especializada em lançamentos de alto padrão no
  Rio, mas atua a partir de Ipanema, fora da região-alvo (Barra da Tijuca/Recreio). Registrado aqui
  só pra não ser pesquisado de novo achando que é da região.
- Construtora Calçada — tem projetos no Recreio dos Bandeirantes (ex.: Lanai Recreio Pontal
  Oceânico), mas é construtora/incorporadora, não imobiliária nem corretor autônomo — fora do
  segmento que a skill pede. A intermediação do lançamento citado é feita pela AddBrokers (CRECI
  9758), uma corretora de lançamentos que também não tem Instagram/site próprio confirmado por busca
  dedicada — fica registrada como pista pra rodada futura, não como candidata desta.

*Corretores:* nenhum nome novo — as buscas por perfis específicos (via Apto.vc, LinkedIn) só
devolveram os mesmos corretores de diretório já avaliados em rodadas anteriores (Diego da Silva
Pires, Marcone Xavier dos Santos, Perquis Beraldini Junior, Isabelle Simonard Rodrigues dos Santos,
Raphael Brandão Baptista da Silva), sem Instagram ou site pessoal achável por busca textual.

**Ainda em aberto, sem reavaliação nesta rodada (carregado de 20/11, nenhuma informação nova
buscada):** Matchimob, Infinity Corretora de Imóveis, Gilberto Almeida Imóveis, Ativa Imobiliária,
Horizon Rio, MN Imóveis, Luciana Ferreira Imóveis, Lopes Enjoy Imóveis (RB/FN), MySide, Imovelum
Plataforma Imobiliária e Imóvel Aqui seguem no mesmo estado reportado em 20/11 (ver aquele relatório
para o detalhe de cada um).

**Checagem de duplicata:** `clientes/` (vazia além do `.gitkeep` — nenhuma imobiliária/corretor
cliente hoje) e `prospeccao/` (só contém a própria pasta `lista-semanal/`, sem pastas de diagnóstico
individual abertas) foram checados. Nenhum nome desta rodada (incluindo os da seção "quase
entraram") é cliente atual nem já foi diagnosticado em pasta própria. Nomes já avaliados em rodadas
anteriores (entrados: Patrimóvel, Special Residence, EGiovanelli, Privilégio Imóveis, Grupo
JTavares, Francisco Campos, RE/MAX Ocean Eagle, RE/MAX Riserva, Ciganimóveis, Prime Rio Imóveis,
Casas Contemporâneas, Realler Imóveis, Andreata Gestão Imobiliária, Américas Imóveis, Luiz Carlos,
Gisely Marques, Ronaldo Carreiro, José Luiz Leão; descartados ou "quase entraram" sem confirmação:
Martins Ferreira Imóveis, Marcia Ewerton, IMOPAR, Coelho da Fonseca, Brasil Brokers, A+ Boutique, Mm
Rio Corretora, Sentineli e Sobral, Elite Imóveis, Guimarães Assessoria, INC. Imobiliária 01 e 02,
Fórmula Imobiliária, ATMA Imóveis, IMOBELLO, Casa ParKes, Alicson Machado, Imobiliária Alto Padrão na
Barra da Tijuca, RioImob, ABN Corretora de Imóveis, Sol Menezes Imóveis, Sawala Consultoria
Imobiliária, Muller Imóveis RJ, Block Imóveis Recreio, Recreio Imóveis, Barra Olímpica Imobiliária,
REMAX Sky/Vix, Confiart/Confiar Imóveis, Imobiliária Bandeirantes, Podium Imobiliária, Morar Rio,
Martinelli Imóveis, JB Andrade, Julio Bogoricin, Thales Castro, Paulo A. Cruz, Italo Lyra, Fernanda
Freitas, Ronaldo Ivan, Best House Consultoria, Rafael Calixto de Moraes, Rosane Nunes, Jhéssica
Soares, Mauro Maidantchik, Isabelle Simonard Rodrigues dos Santos, Ronaldo Batista da Fonseca,
Caroline Rodrigues Gonçalves, Mahnai Imobiliária e Turismo, Ativa Imobiliária, Horizon Rio, MN
Imóveis, Luciana Ferreira Imóveis, Lopes Enjoy Imóveis RB/FN, Matchimob, Infinity Corretora de
Imóveis, Gilberto Almeida Imóveis, MySide, Imovelum Plataforma Imobiliária, Imóvel Aqui) não foram
reincluídos nesta rodada. A Imoverso Imobiliária (caso de referência de diagnóstico, set/2026,
registrado em `_contexto/empresa.md`) também não apareceu nesta rodada e continua fora da lista por
já ter sido trabalhada.
