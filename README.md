# criativos-meta-low-ticket

Skill para Claude que planeja pacotes de criativos em vídeo sem rosto para Facebook e Instagram Ads de produtos digitais low ticket. Faz pesquisa estrutural de concorrentes, propõe ângulos, escreve roteiros em espanhol, cria variações de gancho, textos de anúncio e plano de teste. Não edita vídeos nem publica campanhas.

## O que vem no pacote

```text
criativos-meta-low-ticket/
├── SKILL.md
├── references/
│   ├── estrutura-criativo.md
│   ├── banco-de-ganchos.md
│   ├── pesquisa-biblioteca-anuncios.md
│   └── politica-e-riscos.md
├── templates/
│   └── pacote-criativos.md
└── README.md
```

## Contexto padrão

- Ebook em espanhol sobre cuidados com cães e gatos.
- Preço de referência: US$ 6,90.
- Venda pela Kiwify e tráfego via Meta Ads.
- Público hispanofalante na América Latina, Espanha e Estados Unidos.
- Criativos em espanhol neutro latino-americano; explicações ao usuário em português do Brasil.
- Vídeos verticais 9:16, sem mostrar o rosto do anunciante.

Se o usuário informar outro produto, a skill substitui o contexto padrão. Antes de criar roteiros, confirma o nome e a promessa, o conteúdo real, os bônus, o país, o estilo da voz e os materiais visuais disponíveis.

## Como usar

1. Ative a skill no Claude e peça, por exemplo: “Crie um pacote inicial com três criativos para meu ebook”.
2. Informe ou anexe a capa, o sumário e as páginas reais do produto; a skill não inventa conteúdo que não foi fornecido.
3. Para pesquisa concorrencial, autorize o Claude in Chrome. Se não estiver disponível, envie links ou capturas da Biblioteca de Anúncios.
4. Se já tiver um diagnóstico de `meta-ads-funil-diagnostico`, cole o resultado para a skill direcionar a intervenção ao gargalo correto.
5. Use os roteiros e o plano de teste para produzir e avaliar os anúncios fora da skill. Ela não edita nem publica.

## Instalar no Claude.ai

1. Crie um repositório no GitHub chamado `criativos-meta-low-ticket` e envie a pasta mantendo `SKILL.md`, `references/` e `templates/` na raiz.
2. No GitHub, use **Code → Download ZIP** para baixar o repositório (ou baixe o ZIP já preparado deste pacote).
3. No Claude, abra **Customize → Skills → + Create skill → Upload a skill**.
4. Envie o ZIP que contém a pasta `criativos-meta-low-ticket/` com o `SKILL.md` em seu interior.
5. Ative a skill na lista de Skills. O repositório GitHub funciona como fonte versionada; enviar ao GitHub, sozinho, não instala nem sincroniza automaticamente a skill no Claude.ai.

## Pesquisa e limitações

- A Biblioteca de Anúncios mostra informações públicas de anúncios, mas não comprova vendas, rentabilidade ou ROAS.
- A pesquisa no navegador depende da disponibilidade e autorização do Claude in Chrome. Sem ele, a skill pede links ou capturas de tela.
- As políticas da Meta mudam. A revisão da skill é preventiva e não garante aprovação.
- O plano de teste não inventa benchmarks. Limites numéricos dependem de orçamento, receita líquida, CPA de equilíbrio e dados reais da conta.

## Referências oficiais

- [Anthropic: Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Anthropic: Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- [Meta: Biblioteca de Anúncios](https://www.facebook.com/ads/library/)
- [Meta: Padrões de Publicidade](https://transparency.meta.com/policies/ad-standards/)
- [Meta: Orientações para evitar rejeições](https://www.facebook.com/business/m/small-business/ad-policy-guidance)
