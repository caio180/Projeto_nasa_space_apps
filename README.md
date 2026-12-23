# PlanetMatch — Find the Moon and Mars on Earth

**PlanetMatch** é uma aplicação web que identifica, compara e explica locais da Terra que podem servir como **análogos** para regiões da Lua e de Marte. Utilizando dados abertos da NASA e de outras instituições científicas, a plataforma procura ambientes terrestres com características semelhantes às de locais selecionados nos dois corpos celestes.

O projeto foi desenvolvido pela equipe **NASACODE** para o [NASA Space Apps Challenge 2026](https://www.spaceappschallenge.org/2026/challenges/permanent-moon-base-locations-and-mars/), no desafio [Identify Earth Locations that Analog the Permanent Moon Base Locations and Mars](https://www.spaceappschallenge.org/2026/challenges/permanent-moon-base-locations-and-mars/).

## Acesse o projeto

- **Aplicação online:** https://planetmatch.onrender.com/
- **Repositório:** https://github.com/caio180/Projeto_nasa_space_apps
- **Desafio NASA Space Apps:** https://www.spaceappschallenge.org/2026/challenges/permanent-moon-base-locations-and-mars/

## Sobre o projeto

Antes de enviar equipamentos e missões tripuladas à Lua ou a Marte, agências espaciais utilizam ambientes da Terra para testar tecnologias, estudar terrenos e simular determinadas condições de exploração. Desertos, regiões polares, crateras e áreas vulcânicas podem apresentar características úteis para essas pesquisas.

Entretanto, nenhum lugar terrestre reproduz completamente as condições encontradas na Lua ou em Marte. Além disso, a semelhança depende da finalidade da análise: uma região adequada para testar a navegação de um rover pode não ser a mais indicada para estudos de astrobiologia.

O PlanetMatch busca tornar essa comparação mais sistemática. Em vez de considerar apenas a aparência dos lugares, a plataforma utiliza critérios mensuráveis, dados científicos e uma classificação explicável para indicar quais regiões terrestres apresentam maior proximidade com o alvo escolhido.

## Funcionalidades

A experiência é organizada em seis etapas:

| Etapa | Descrição |
|---|---|
| **01 — Objetivo** | Seleção do tipo de análise: navegação de rovers, astrobiologia ou operações de base. Cada objetivo apresenta seus critérios e respectivos pesos. |
| **02 — Alvo** | Escolha de uma região da Lua ou de Marte para realizar a comparação. |
| **03 — Busca** | Análise de 20 locais terrestres, incluindo 15 regiões de referência e 5 áreas brasileiras. |
| **04 — Ranking** | Classificação dos locais de acordo com a distância calculada, com detalhamento dos critérios, dados ausentes e validação por referências conhecidas. |
| **05 — Mapa e visualização** | Exibição dos candidatos em um mapa interativo, com acesso à comparação dos terrenos, modelos de relevo 3D e imagens. |
| **06 — Passaporte científico** | Geração de um relatório com métricas, evidências, fontes, limitações e proposta de experimento. O conteúdo pode ser exportado em Markdown ou JSON. |

### Objetivos de análise

- **Navegação de rovers:** considera características do terreno relevantes para a mobilidade, como declividade e rugosidade em diferentes escalas.
- **Astrobiologia:** considera fatores ambientais, como aridez, carbono orgânico do solo, vegetação e temperatura.
- **Operações de base:** avalia características relacionadas à adequação do terreno para pouso e possíveis operações de superfície.

### Comparação explicável

O ranking utiliza uma distância ponderada entre os valores padronizados dos critérios do local terrestre e do alvo lunar ou marciano.

A plataforma não apresenta um percentual universal de semelhança. O resultado depende do objetivo selecionado e dos pesos definidos para cada critério. Valores menores indicam maior proximidade dentro dos parâmetros analisados, não uma equivalência completa entre os ambientes.

Dados ausentes não são tratados como notas: eles são desconsiderados no cálculo e identificados nos resultados.

## Tecnologias utilizadas

O PlanetMatch foi desenvolvido como uma aplicação **Full Stack**, separando a interface web, a API responsável pelo processamento das informações e os serviços externos utilizados para obter dados científicos.

### Frontend

- **[React](https://react.dev/):** biblioteca utilizada para construir a interface da aplicação por meio de componentes reutilizáveis e elementos interativos.
- **[TypeScript](https://www.typescriptlang.org/):** utilizado também no frontend, permitindo tipar componentes, propriedades e dados recebidos da API.
- **[Vite](https://vite.dev/):** ferramenta responsável pelo ambiente de desenvolvimento e pela geração da versão de produção do frontend.

A interface permite selecionar objetivos e regiões, consultar os resultados da análise, explorar o ranking e acessar as comparações detalhadas.

### Backend

- **[Node.js](https://nodejs.org/):** ambiente de execução JavaScript utilizado para executar o servidor e a lógica do backend.
- **[TypeScript](https://www.typescriptlang.org/):** linguagem utilizada no desenvolvimento do backend, adicionando tipagem estática ao JavaScript e auxiliando na organização e manutenção do código.
- **[Express](https://expressjs.com/):** framework utilizado para estruturar o servidor HTTP, definir as rotas da API REST e receber as requisições enviadas pelo frontend.

O backend concentra as regras de análise, os cálculos de comparação, a organização dos resultados e a comunicação com as fontes externas de dados. Sua estrutura é organizada em diretórios responsáveis por modelos, serviços, controladores e rotas.

### Mapas e visualização 3D

- **[Three.js](https://threejs.org/):** biblioteca utilizada para renderizar e explorar modelos tridimensionais de relevo, permitindo visualizar diferenças de terreno com maior profundidade.
- **[MapLibre GL JS](https://maplibre.org/):** biblioteca utilizada na apresentação de mapas interativos e na localização dos candidatos analisados.

Essas ferramentas complementam a análise numérica com recursos visuais, facilitando a exploração dos locais e a comparação entre as superfícies.

### Integração com APIs e dados científicos

A aplicação consulta fontes externas para reunir informações ambientais, topográficas, geológicas e imagens de diferentes regiões da Terra, da Lua e de Marte.

Entre as principais fontes e conjuntos de dados utilizados estão:

- **NASA POWER:** informações climáticas, como temperatura, precipitação, vento, umidade e radiação solar.
- **NASA MODIS:** dados de vegetação e temperatura da superfície.
- **NASA GIBS:** recursos de mapas e imagens para visualização geográfica.
- **NASA PDS Geosciences:** dados de composição da superfície lunar e marciana.
- **Microsoft Planetary Computer:** acesso a conjuntos de dados geoespaciais, incluindo Copernicus DEM e Sentinel-2.
- **USGS Astrogeology:** dados de relevo e imagens de Marte e da Lua.
- **ISRIC SoilGrids:** informações sobre propriedades e composição dos solos.
- **Macrostrat:** dados e mapas relacionados à geologia.

As fontes são utilizadas conforme a disponibilidade de cada tipo de informação e sua aplicação nos critérios de comparação. O projeto também registra a procedência dos dados no passaporte científico.

## Arquitetura do projeto

O repositório está dividido em duas aplicações principais: `backend`, responsável pela API e pelo processamento dos dados, e `frontend`, responsável pela interface e pela visualização das informações.

```text
Projeto_nasa_space_apps/
├── backend/
│   ├── controller/       # Tratamento das requisições
│   ├── model/            # Regras de negócio, métricas e cálculos
│   ├── routes/           # Definição dos endpoints da API
│   ├── services/         # Integração com fontes externas e processamento
│   ├── .env              # Variáveis de ambiente locais
│   ├── .env.example      # Exemplo de configuração das variáveis
│   ├── .gitignore
│   ├── index.ts          # Ponto de entrada do backend
│   ├── package.json
│   ├── package-lock.json
│   └── tsconfig.json
│
├── frontend/
│   ├── src/
│   │   ├── components/   # Componentes da interface
│   │   ├── api.ts        # Comunicação com a API do backend
│   │   ├── App.tsx       # Componente principal da aplicação
│   │   ├── main.tsx      # Inicialização do frontend
│   │   ├── styles.css    # Estilos da aplicação
│   │   ├── types.ts      # Tipagens utilizadas no frontend
│   │   └── vite-env.d.ts
│   ├── .gitignore
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   ├── tsconfig.tsbuildinfo
│   └── vite.config.ts
│
├── LICENSE
└── README.md
```

> As pastas `node_modules` e os arquivos gerados localmente não são detalhados como parte do código-fonte principal. O arquivo `.env` contém configurações locais e não deve receber credenciais ou informações sensíveis no repositório. O `.env.example` serve como referência para essas configurações.

### Comunicação entre frontend e backend

O frontend realiza requisições HTTP à API REST para obter os objetivos disponíveis, consultar os locais, solicitar rankings e carregar as informações necessárias para as comparações.

O backend recebe essas requisições, executa as regras e os cálculos correspondentes e, quando necessário, consulta serviços externos. Em seguida, organiza os dados e retorna as respostas para a interface.

Essa separação permite manter a apresentação visual independente das regras de processamento e das integrações com as fontes científicas.

### Principais rotas da API

| Método e rota | Descrição |
|---|---|
| `GET /api/objetivos` | Retorna os objetivos, critérios, pesos e informações sobre o índice de comparação. |
| `GET /api/ranking?objetivo=rover&local=jezero` | Retorna os locais terrestres ordenados pela distância em relação ao alvo. |
| `GET /api/passaporte?objetivo=&local=&candidato=` | Gera as informações do passaporte científico de um candidato. |
| `GET /api/compatibilidade?local=&analogo=` | Retorna a comparação detalhada entre o local terrestre e o alvo. |
| `GET /api/locais` e `GET /api/analogos` | Retornam as regiões da Lua e de Marte e as fichas dos locais terrestres. |
| `POST /api/relevo` e `GET /api/locais/:id/relevo` | Disponibilizam os dados de relevo utilizados nas visualizações. |
| `POST /api/imagem` e `GET /api/locais/:id/imagem` | Disponibilizam imagens dos locais terrestres e dos alvos. |
| `GET /api/ambiente?lon=&lat=` | Retorna informações ambientais de um ponto da Terra. |
| `GET /api/locais/:id/composicao` | Retorna dados de composição da superfície do alvo. |

## Resultados e contribuições

O projeto realiza comparações para diferentes objetivos e utiliza regiões conhecidas como referências para avaliar os resultados do método.

Entre os resultados documentados estão:

| Objetivo e alvo | Referência conhecida | Resultado da referência | Novo candidato destacado |
|---|---|---:|---|
| Astrobiologia — Cratera Jezero (Marte) | Deserto do Atacama | 7º de 20 | Cratera El’gygytgyn |
| Operações de base — Mons Mouton (Lua) | Cratera de Haughton | 1º de 20 | Planalto de Putorana |
| Navegação de rovers — Cratera Jezero (Marte) | Vale da Morte | 19º de 20 | **Jalapão (TO), 2º de 20** |

Um dos destaques do projeto é a identificação do Jalapão, no Tocantins, como um candidato promissor para estudos relacionados à navegação de rovers. Esse resultado representa uma hipótese baseada nos critérios avaliados e ainda depende de validação em campo.

## Cuidados metodológicos e limitações

A comparação considera diferenças entre os dados utilizados, como resolução espacial, escala de medição e características dos sensores. Para reduzir distorções, a plataforma busca comparar áreas equivalentes e utilizar resoluções compatíveis.

Também são consideradas limitações importantes:

- A busca avalia 20 locais selecionados, não todas as regiões do planeta.
- A resolução dos modelos de relevo não permite medir elementos muito pequenos, como pedras e degraus.
- Os modelos de elevação da Terra podem incluir vegetação e construções, enquanto os modelos lunares e marcianos representam o terreno.
- Nenhum ambiente terrestre reproduz integralmente a gravidade, a pressão atmosférica e a radiação da Lua ou de Marte.
- Os novos candidatos identificados pelo projeto são hipóteses e precisam de estudos adicionais e validação em campo.

## Fontes científicas e referências

O PlanetMatch utiliza conjuntos de dados de agências espaciais e instituições científicas, além de estudos técnicos para fundamentar os critérios de comparação.

- [NASA Planetary Analogs](https://science.nasa.gov/solar-system/planetary-analogs/)
- [Microsoft Planetary Computer — Copernicus DEM GLO-30](https://planetarycomputer.microsoft.com/dataset/cop-dem-glo-30)
- [USGS Astrogeology](https://stac.astrogeology.usgs.gov/)
- [NASA POWER](https://power.larc.nasa.gov/)
- [ISRIC SoilGrids](https://soilgrids.org/)
- [NASA GIBS](https://www.earthdata.nasa.gov/engage/open-data-services-software/earthdata-developer-portal/gibs-api)
- [NASA PDS Geosciences](https://pds-geosciences.wustl.edu/)
- Shepard et al. (2001) — [Rugosidade de terrenos naturais em diferentes escalas](https://doi.org/10.1029/2000JE001429).
- Kreslavsky & Head (2000) — [Rugosidade de Marte em escala de quilômetros](https://doi.org/10.1029/2000JE001259).
- Chavez (1988) — [Correção do espalhamento atmosférico em imagens](https://doi.org/10.1016/0034-4257(88)90019-3).

## Equipe

Projeto desenvolvido pela equipe **NASACODE** durante o NASA Space Apps Challenge 2026.

---

**PlanetMatch — aproximando a exploração espacial da Terra por meio de dados, tecnologia e ciência.**
