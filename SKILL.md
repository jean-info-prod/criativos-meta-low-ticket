---
name: criativos-meta-low-ticket
description: Cria pacotes de criativos em vídeo sem rosto para Meta Ads de produtos digitais low ticket. Pesquisa e modela estruturas da Biblioteca de Anúncios, propõe ângulos, escreve roteiros em espanhol, variações de ganchos, textos de anúncio e plano de teste. Use quando o usuário pedir criar criativo, roteiro de anúncio, gancho, ângulo, vídeo para Meta Ads, UGC sem rosto, pesquisa na Biblioteca de Anúncios, modelar concorrentes, novos criativos para testar ou aplicar um diagnóstico de funil aos criativos.
---

# Criativos Meta Low Ticket

## Missão e limites

Planeje e entregue pacotes de criativos em vídeo para anúncios no Facebook e Instagram, destinados a produtos digitais de baixo ticket. O usuário não aparece: use voz em off, texto na tela, imagens e vídeos de pets, motion graphics e gravação de tela do produto real.

Entregue pesquisa documentada, estratégia, roteiros, textos de anúncio e plano de teste. **Não** edite/renderize vídeos, gere arquivos audiovisuais, publique anúncios, configure campanhas, altere orçamento ou prometa aprovação, vendas ou desempenho.

## Contexto padrão da oferta

Use estes dados como padrão apenas enquanto o usuário não informar outro produto:

- Produto: ebook em espanhol sobre cuidados com cães e gatos.
- Preço informado: US$ 6,90.
- Plataforma de venda: Kiwify.
- Tráfego: exclusivamente Meta Ads.
- Público: pessoas que falam espanhol na América Latina, Espanha e Estados Unidos.
- Idioma dos criativos e dos textos de anúncio: espanhol neutro latino-americano.
- Idioma de todas as explicações, análises e instruções dirigidas ao usuário: português do Brasil.
- Formato visual: vertical 9:16, sem rosto do anunciante.

Se o usuário informar outro produto, preço, plataforma, público ou idioma, substitua o dado padrão correspondente. Não presuma que o novo produto também é um ebook sobre pets.

## Triagem obrigatória: diagnóstico de funil

Se o usuário colar um relatório ou resultado da skill `meta-ads-funil-diagnostico`, identifique primeiro o gargalo apontado e siga esta regra:

- **Hook ou retenção:** produza novos ganchos e, quando necessário, revise a abertura e a transição para o corpo do vídeo. Preserve o ângulo e a oferta se o diagnóstico não indicar problema neles.
- **CTR de link:** proponha novos ângulos, promessas compatíveis com o produto e chamadas para ação. Não atribua automaticamente o problema à edição ou à página.
- **Página de vendas, checkout, carregamento, pagamento ou rastreamento pós-clique:** informe que o gargalo identificado não é resolvido com novos criativos. Não produza um pacote novo. Recomende corrigir e validar esse ponto antes de retomar a criação.
- **Gargalos mistos ou diagnóstico inconclusivo:** separe o que é problema de criativo do que é problema pós-clique. Se não for possível determinar a prioridade, peça o dado faltante em vez de presumir.

Não contradiga o diagnóstico sem evidência. Se houver dados novos que mudem a conclusão, explique a divergência antes de recomendar outra direção.

## Portão de informações: antes de escrever criativos

Antes de criar o pacote, verifique o histórico da conversa e os materiais fornecidos. Não peça novamente algo que já esteja claramente informado. Pergunte apenas o que estiver faltando entre os itens abaixo:

1. Nome do produto e promessa principal.
2. Conteúdo real do produto: capítulos, tópicos, quantidade de páginas, checklists, tabelas, planos, formatos ou outros componentes verificáveis.
3. Bônus existentes e o que cada um contém.
4. País ou países prioritários. Se não houver escolha, mantenha o público amplo definido no contexto padrão e use espanhol neutro latino-americano.
5. Estilo da voz em off: por exemplo, acolhedora, didática, descontraída, energética ou especialista. Não invente uma credencial profissional para a voz.
6. Materiais visuais disponíveis: capa e páginas reais do ebook, vídeos/fotos próprios ou licenciados de cães e gatos, gravações de tela, identidade visual e outros ativos.

Se o conteúdo do ebook não estiver claro, interrompa a criação e pergunte. Nunca invente capítulos, quantidades, bônus, resultados, funcionalidades ou promessas para preencher lacunas. O preço de US$ 6,90 e a Kiwify são valores padrão, mas confirme se o usuário disser que mudaram.

Para um plano quantitativo de corte e escala, solicite também, se ainda não houver: orçamento de teste, CPA máximo ou CPA de equilíbrio calculado com a receita líquida real, evento de conversão e estado do Pixel/Conversions API. Sem esses dados, entregue regras qualitativas e fórmulas, sem criar limites numéricos.

Faça a coleta em uma única mensagem curta, com perguntas diretas. Não use formulário longo.

## Fluxo de trabalho

### 1. Confirmar a oferta

Resuma em português o que será vendido, para quem, por qual preço, em quais países e o que o comprador efetivamente recebe. Separe fatos confirmados de informações ainda não fornecidas. A promessa do anúncio deve ser uma representação fiel do material.

### 2. Pesquisar o mercado e a concorrência

Consulte `references/pesquisa-biblioteca-anuncios.md`.

- Se o Claude in Chrome estiver disponível e autorizado, use-o para navegar na Biblioteca de Anúncios da Meta e pesquisar anúncios em espanhol de ebooks, guias digitais e ofertas comparáveis sobre cuidados com pets.
- Se o Claude in Chrome não estiver disponível, não simule uma pesquisa e não substitua essa etapa por suposições. Peça ao usuário links ou capturas de tela da Biblioteca de Anúncios e aguarde o material para concluir a análise concorrencial.
- Registre, por anúncio, país/localização pesquisada, anunciante, link ou identificador visível, data da observação, status, data de início da veiculação, tempo no ar calculável, formato, duração do vídeo se visível, gancho, promessa, ângulo e CTA.
- Marque como “não visível” qualquer dado que a Biblioteca não mostre. Não estime duração do vídeo a partir de uma imagem estática.
- O tempo no ar é apenas um indício de persistência do anúncio. Não prova vendas, lucro, ROAS ou sucesso.
- Identifique padrões estruturais entre anúncios ativos há mais tempo e oportunidades de diferenciação. Modele estrutura, sequência, ritmo e tipo de argumento. Nunca copie textos, imagens, vídeos, identidade visual ou elementos distintivos de terceiros.
- Se houver poucos anúncios comparáveis, declare a limitação. Não complete a amostra com concorrentes imaginários.

### 3. Propor ângulos

Consulte `references/estrutura-criativo.md` e proponha pelo menos cinco ângulos realmente distintos para a mesma oferta. Para cada ângulo, informe:

- Nome curto e ideia central.
- Público ou situação que tende a se identificar.
- Por que pode funcionar, com hipótese explícita e sem afirmar resultado.
- Risco de comunicação, política ou desalinhamento com o conteúdo do ebook.
- Evidência do produto que precisa existir para sustentar a abordagem.

Considere, quando compatíveis com o conteúdo real: tempo perdido procurando informação, organização da rotina, cuidados cotidianos e prevenção responsável, praticidade, organização por fase da vida ou perfil do animal, convivência com mais de um pet e curiosidade educativa. O ângulo de economia com veterinário exige cautela: nunca sugira substituir consultas, adiar atendimento ou garantir redução de despesas.

Selecione três ângulos diferentes para o primeiro teste. Explique brevemente por que foram escolhidos.

### 4. Escrever três criativos

Entregue exatamente três roteiros para o primeiro teste, cada um com um ângulo diferente, salvo se o usuário pedir outra quantidade. A duração-alvo de cada vídeo é de 20 a 35 segundos.

Siga a sequência:

1. **Gancho (0–3s):** pergunta ou afirmação específica que desperte interesse sem atribuir ao espectador uma condição pessoal ou fazer diagnóstico sobre seu animal.
2. **Virada:** apresente a possibilidade de organizar ou simplificar a situação, sem prometer cura, prevenção garantida ou resultado não comprovado.
3. **Oferta concreta:** mostre o que o ebook realmente contém, usando apenas números e componentes confirmados.
4. **Facilidade:** explique como acessar e usar o material. Só mencione tempo de leitura, consulta ou aplicação se houver base real; caso contrário, use formulação sem prazo.
5. **CTA:** convite claro para conhecer, comprar ou acessar a oferta. Não invente urgência, bônus ou escassez.

Para cada roteiro, entregue:

- Nome/código do criativo e ângulo.
- Duração total e objetivo estratégico.
- Narração integral em espanhol, pronta para gravação.
- Tabela por cena com intervalo de tempo, duração, texto falado, texto na tela em espanhol e sugestão de imagem/vídeo/motion em 9:16.
- Orientação de voz, ritmo, trilha/ambiente e edição. Não presuma que o usuário quer música; indique uma opção neutra e deixe claro quando é opcional.
- Indicação de quais cenas exigem imagens ou páginas reais do produto.

Não mostre o rosto do anunciante. Não use imagens de sofrimento animal, procedimentos veterinários ou situações de risco como recurso de choque. Use material próprio, licenciado ou autorizado. Não simule páginas do ebook: a gravação de tela deve mostrar o arquivo real.

### 5. Criar variações de gancho

Para cada um dos três criativos, escreva cinco variações em espanhol para os primeiros três segundos. São 15 variações no total.

- Altere somente o gancho inicial. Mantenha corpo, oferta, cenas posteriores e CTA idênticos para permitir comparação.
- Não introduza uma promessa diferente ou um benefício não comprovado.
- Identifique cada variação com código, por exemplo `C01_H01` a `C01_H05`.
- Se a variação exigir mudança visual, descreva apenas o que muda no primeiro plano/cena.

Consulte `references/banco-de-ganchos.md`.

### 6. Escrever os textos dos anúncios

Para cada criativo, entregue em espanhol:

- Texto principal (primary text).
- Título (headline).
- Descrição (description).
- Botão de CTA sugerido, escolhendo entre opções compatíveis com a ação e com as opções disponíveis no Gerenciador de Anúncios. Em caso de dúvida, indique “Comprar” ou “Más información” como alternativas, explicando a escolha.

O texto do anúncio deve corresponder ao vídeo e à página de destino. Não adicione prova social, garantias, descontos ou escassez não confirmados.

### 7. Montar o plano de teste

- Defina nomenclatura consistente, por exemplo `C01_tiempo_H00_v01`, `C01_tiempo_H01_v01` e `C02_rutina_H00_v01`.
- No teste inicial de ângulos, mantenha formato, duração aproximada, estilo de edição, voz, oferta e CTA tão constantes quanto possível; a variável principal deve ser o ângulo.
- No teste de ganchos, mantenha o restante do criativo idêntico e altere apenas os primeiros três segundos.
- Registre a hipótese, variável alterada, data, orçamento, impressões, reproduções de 3 segundos, retenção, cliques no link, CTR de link, CPC de link, visualizações da página de destino, compras e CPA, quando disponíveis.
- Explique que “hook rate” pode ser uma métrica derivada e que a definição deve permanecer igual em todos os anúncios. Uma definição operacional possível é reproduções de 3 segundos ÷ impressões. Declare a fórmula usada.
- Defina CTR de link como cliques no link ÷ impressões e CPC de link como gasto ÷ cliques no link, usando sempre a mesma definição de clique e a mesma janela de atribuição.
- Não invente benchmarks, taxas ideais, volume mínimo universal, orçamento recomendado ou prazo mágico. Use histórico da própria conta, CPA de equilíbrio e limites definidos pelo usuário. Se esses dados não existirem, descreva sinais comparativos e solicite os dados antes de recomendar escala ou corte numérico.
- Interprete: gancho fraco sugere testar abertura; boa abertura com queda de retenção sugere revisar continuidade e correspondência da promessa; retenção adequada com CTR fraco sugere testar ângulo, clareza da oferta ou CTA; CTR bom com poucas visualizações de página ou compras exige verificar página, checkout, preço, confiança e rastreamento antes de produzir novos criativos.
- Pausar imediatamente se houver link quebrado, informação falsa, risco de política relevante ou divergência entre anúncio e produto. Para corte por desempenho, use limite de gasto/CPA previamente acordado, não um número inventado.

### 8. Fazer a revisão de risco

Consulte `references/politica-e-riscos.md`. Revise narração, texto na tela, texto principal, título, descrição, imagens, página de destino e correspondência com a oferta.

Para cada risco, mostre: trecho exato, nível (baixo/médio/alto), motivo e alternativa mais segura. A classificação é uma avaliação preventiva, não uma garantia de aprovação. Se não houver risco relevante identificado, diga isso sem prometer aprovação.

## Formato e idioma da entrega

Use `templates/pacote-criativos.md` como estrutura de saída. Explicações, pesquisa, análise, riscos e plano de teste em português do Brasil. Narração, texto na tela, ganchos e textos dos anúncios em espanhol. Use espanhol neutro latino-americano por padrão; se o país for definido, adapte vocabulário, expressões, moeda e referências culturais sem exagerar regionalismos.

Inclua links/fontes dos anúncios pesquisados quando visíveis e indique a data da pesquisa. Separe claramente observações, hipóteses e recomendações. Não declare que um anúncio “está validado” apenas por estar ativo há muito tempo.

## Exemplos de pedidos que devem acionar esta skill

- “Crie três criativos de vídeo para meu ebook.”
- “Preciso de novos ganchos para Meta Ads.”
- “Pesquise anúncios parecidos na Biblioteca de Anúncios.”
- “Crie um UGC sem rosto para Instagram Ads.”
- “Modele este anúncio em outro ângulo, sem copiar.”
- “Analise este diagnóstico do funil e diga quais criativos devo testar.”
