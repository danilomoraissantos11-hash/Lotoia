# LotoMind

Painel em português para análise de concursos e geração de combinações. É uma ferramenta independente, não registra apostas nem processa pagamentos. Sorteios são independentes: o score de aderência **não** representa a chance de ganhar.

## Abrir no navegador, sem instalação

Na prévia do projeto, clique em **Baixar HTML** na barra superior (ícone de download no celular) ou em **Baixar Index.html** no rodapé. Abra o arquivo em um navegador moderno. Não é preciso instalar o Node ou manter uma pasta de arquivos ao lado dele. A rota `/Index.html` mostra o mesmo arquivo no navegador e `/Index.html?baixar=1` inicia o download.

O arquivo inclui os estilos, as fontes, a imagem e os oito históricos. Quando aberto pelo disco, ele usa o modelo local e tenta atualizar concursos diretamente nas fontes públicas se houver acesso à internet. Se as consultas forem bloqueadas, ele mostra “Modo local”. Os jogos salvos no navegador não são exportados; o armazenamento do arquivo local é independente do site e depende das permissões do navegador.

Para recriar o arquivo na raiz do projeto depois de mudar a interface ou os dados, rode `npx tsx scripts/exportar-html.ts` após instalar as dependências.

## Execução

Node.js 22, Next.js (App Router), React, TypeScript, Tailwind CSS, PostgreSQL e Drizzle ORM. O projeto usa o runtime Next.js tanto para a interface quanto para as rotas de servidor. As fontes são empacotadas localmente.

1. Instale com `npm ci`.
2. Configure `DATABASE_URL` no servidor e use o banco correspondente na configuração do Drizzle. Aplique `npx drizzle-kit push` ao banco local preparado.
3. Inicie com `npm run dev` para desenvolver. Para produção, compile com `npm run build` e use o runtime de produção da plataforma.
4. Testes: `npx tsx --test tests/lottery.test.ts`. Lint: `npx eslint src scripts tests`. Tipos: `npx next typegen` e `npm exec tsc -- --noEmit`.

## Dados e sincronização

- A rota `GET /api/resultados/[game]` aceita uma das oito modalidades de `src/lib/lottery.ts`. `?desde=N` devolve as alterações **incluindo** N, para permitir a correção do último resultado já baixado. Não se aceitam URLs de origem do cliente.
- A fonte preferencial é o [Portal Loterias CAIXA](https://servicebus2.caixa.gov.br/portaldeloterias/api/megasena). Na indisponibilidade, usa-se a [API pública alternativa de resultados](https://github.com/guto-alves/loterias-api). Os dados são normalizados e validados no servidor. Uma fonte alternativa pode ter atraso; confirme os resultados na [CAIXA](https://loterias.caixa.gov.br/).
- A consulta ocorre ao abrir uma modalidade, ao recuperar a conexão, a cada dois minutos com a página visível e antes de gerar ou trocar um jogo. A tabela `lottery_results`, indexada por modalidade e concurso, guarda apenas resultados públicos sincronizados. Na falta de rede, a aplicação em uso mantém o histórico disponível e sinaliza o modo local. Não são fabricados resultados nem prêmios.
- Os arquivos `public/dados` foram compactados a partir do histórico da API pública alternativa. Lacunas da Timemania foram completadas com [eitchtee/loterias.json](https://github.com/eitchtee/loterias.json); o concurso 1307 foi conferido também em [loteria.json](https://github.com/guilhermeasn/loteria.json) e [Gazeta do Povo](https://especiais.gazetadopovo.com.br/loterias/resultado-timemania-concurso-1307-terca-feira-19-03-2019/). Para renovar a base distribuída com a aplicação, use `npx tsx scripts/historico.ts` ou informe as modalidades como argumentos. O importador rejeita séries incompletas. Reconstrua a aplicação depois de atualizar os arquivos.
- Histórico local, configurações, sugestões e volante são armazenados no navegador, respectivamente nas chaves `caixa_cache_*`, `caixa_config_*`, `caixa_jogos_*` e `caixa_salvos_*`. O sufixo é sempre a modalidade. Limpar os dados do site remove os jogos deste dispositivo.

Os novos jogos da Timemania usam a [relação de clubes do ciclo 2026–2028](https://primeirapagina.com.br/loterias/timemania-2026-2028-governo-divulga-lista-com-80-clubes-veja-quem-entra-na-nova-edicao/), em `src/lib/clubs.ts`. Revise essa relação a cada novo ciclo. Os concursos históricos conservam também as equipes das listas anteriores.

## Motor

O histórico entra em ordem crescente. Na Dupla Sena cada sorteio é uma observação; a conferência dos dois resultados é separada. O atraso atual conta os sorteios desde a última ocorrência, e a média usa apenas os intervalos completos sem ocorrência. Frequência total e dos últimos 50 sorteios, atraso relativo, matriz regularizada de coocorrências, distribuição, paridade, somas e sequências compõem o perfil descritivo. A seleção ponderada é sem reposição; os candidatos são comparados por aderência e diversidade. A faixa P25–P75 de soma é escalada pelo tamanho da aposta, não é uma previsão.

Para a faixa principal a razão é C(tamanho do universo, dezenas sorteadas) / C(dezenas marcadas, dezenas sorteadas). A +Milionária inclui o fator dos trevos; a Dupla Sena exibe a chance por sorteio. Os valores são apresentados em denominadores inteiros, seguindo a tabela da Lotomania para os 20 acertos.

### IA opcional

Não é preciso chave para o modelo probabilístico local. Para a curadoria opcional de justificativas, configure `OPENAI_API_KEY` e, se desejado, `OPENAI_MODEL` (padrão: `gpt-4o-mini`, com suporte a saídas estruturadas da Responses API). Nunca use o prefixo `NEXT_PUBLIC_` para a chave. Em uma geração, a rota `POST /api/insights` envia somente a estratégia, a modalidade e métricas agregadas. A resposta escolhe entre justificativas compostas com valores calculados localmente; o modelo não escreve previsões nem altera as probabilidades. Falhas, timeout ou ausência da chave mantêm a explicação local.
