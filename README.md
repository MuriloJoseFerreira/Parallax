# Parallax
Uma atividade da faculdade da disciplina de Desenvolvimento Web, sobre o referente conteúdo de utilização de Parallax no css.
# Sabaton — Arquivo de Campanha
 
Hotsite com efeito parallax sobre música e história militar, inspirado nas
letras da banda de power metal **Sabaton**. Feito com **HTML e CSS puro**
(sem frameworks e sem JavaScript).
 
> Projeto de fã, sem qualquer vínculo oficial com a banda Sabaton, sua
> gravadora ou empresários.
 
## Estrutura do projeto
 
```
sabaton-hotsite/
├── index.html          # Página inicial com os 6 blocos parallax
├── style.css            # Estilo compartilhado por todas as páginas
├── quem-somos.html       # Sobre o projeto
├── nossa-historia.html   # Linha do tempo do projeto
├── contato.html          # Contato (link mailto)
└── endereco.html         # Endereço + mapa incorporado
```
 
## Sobre a página inicial
 
A `index.html` traz 6 seções em efeito parallax (`background-attachment: fixed`),
cada uma com uma imagem de fundo, uma legenda (`.caption`) e um bloco de texto
(`.box1` / `.box2`) com um link explicando o episódio histórico por trás da
música:
 
| # | Faixa / Tema | Contexto histórico |
|---|---|---|
| 1 | Sabaton | Origem e proposta da banda |
| 2 | Primo Victoria | Desembarque na Normandia (Dia D, 1944) |
| 3 | Bismarck | O encouraçado alemão Bismarck (1941) |
| 4 | The Last Stand | Saque de Roma e a Guarda Suíça (1527) |
| 5 | Ghost Division | 7ª Divisão Panzer de Rommel (1940) |
| 6 | Winged Hussars | Cerco de Viena (1683) |
 
## Rodapé
 
Presente em todas as páginas, com links para:
 
- **Quem somos** — apresentação do projeto
- **Nossa História** — linha do tempo de como o site surgiu
- **Contato** — e-mail clicável (`mailto:`)
- **Endereço** — endereço de referência com mapa incorporado do Google Maps
## Tecnologias
 
- HTML5
- CSS3 (Flexbox, `background-attachment: fixed` para o parallax, media query
  para telas pequenas)
## Créditos
 
- Imagens de fundo: [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page)
- Mapa: Google Maps
