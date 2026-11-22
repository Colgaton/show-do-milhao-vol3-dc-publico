# Show do Milhão Volume 3 para Dreamcast

*Ferramentas usadas na conversão do jogo Show do Milhão Volume 3 de PC para Dreamcast*

Esse repositório contém as ferramentas para conversão de imagens, sons e vídeos do jogo Show do Milhão Volume 3 de PC para Dreamcast. O binário do jogo para Dreamcast também está disponível nesse repositório.

O que é o Show do Milhão Volume 3? Um jogo de PC lançado no final da década de 90. Existem vários volumes, essa é a conversão do volume 3.

## Histórico

Eu iniciei esse projeto entre 2002 e 2003, quando entrei em contato com alguém da Tectoy, acho que da área de marketing, e perguntei se eles teriam interesse em fazer uma versão para Dreamcast. Houve um interesse inicial, mas logo me avisaram que estavam encerrando a comercialização do Dreamcast no Brasil. Então eu meio que desisti da ideia.

*Vídeo de uma versão bem preliminar. A interface é totalmente diferente, eu provavelmente não estava usando o Volume 3 naquele momento:*

<P align='center'>
<a href="https://www.youtube.com/watch?v=_7hHcNM91Ko">
  <img src="https://img.youtube.com/vi/_7hHcNM91Ko/hqdefault.jpg" alt="Watch the demo" width="480">
</a>
</P>

*Imagens:*

<P align='center'>
<img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/4d2415ca-1cbe-46ec-a69c-4047e0ebc43e" />
<img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/fc1697e8-5cba-4a86-a34c-35906e238ba8" />
<img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/74240231-c10d-4fa0-a65a-dba25582dd62" />
<img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/2a95ff7d-a708-46af-ac72-cf3a266f76bf" />
</P>


Depois de um tempo eu decidi continuar o projeto, mas mudando o tema para um estilo egípcio: Um explorador havia entrado em uma piramide, e em cada nível ele enfrentava um novo chefe, com novas perguntas. Um amigo de um amigo me ajudou com imagens pre-renderizadas, mas o projeto acabou sendo colocado na gaveta novamente.

*Imagens da versão com tema egípcio (Como eu não tenho mais contato com a pessoa que fez as imagens não irei postar as originais):*

<P align='center'>
<img width="800" height="385" alt="image" src="https://github.com/user-attachments/assets/19957beb-8b2b-4307-a27a-5004fe7b94a8" />
<img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/a8d12c48-98b9-4a8a-873a-68b0e451b280" />
</P>


De lá pra cá, todo ano eu trabalhava algumas horas no jogo para ver onde ele ia. Por diversas vezes eu mudei a direção do projeto: ele voltou a ser um clone do Show do Milhão, depois uma plataforma genérica e customizável onde voce poderia criar seus próprios jogos, ou um jogo de perguntas e respostas totalmente novo, até a voltar a ser o Show do Milhão novamente. Eu inclusive implementei algumas coisas diferentes, como carregar perguntas do cartão SD, ou um kit de customização onde o usuário poderia suas próprias imagens e sons. Tudo isso foi implementado em algum momento, mas acabei desistindo porque o projeto já estava ficando muito complexo.

Até que esse ano eu resolvi finalmente arregaçar as mangas e fazer uma conversão total, fiel, com as imagens e tudo mais, para finalmente poder lançá-lo. Sim, mais de 20 anos depois.

*Vídeo Protótipo:*

<P align='center'>
<a href="https://www.youtube.com/watch?v=hIb52MMCqOc">
  <img src="https://img.youtube.com/vi/hIb52MMCqOc/hqdefault.jpg" alt="Watch the demo" width="480">
</a>
</P>


## IA

O uso de inteligência artificial está em todos os lugares hoje em dia, mas ela não foi usada nesse projeto. O código desse jogo foi escrito por mim, por pior que ele seja. Vou liberar o código fonte no futuro, mas sinceramente não existe nada de interessante nele, é feio e mal otimizado. Eu não sou programador, ele foi feito como um hobby.

## Voce precisa de uma cópia do jogo

Sim, procure online ou compre em algum sebo, mas voce precisa de uma cópia do jogo. Por causa da lei de direitos autorais eu não posso distribuir os arquivos. **Apenas o Show do Milhão Volume 3 é suportado!**

- Instale o jogo normalmente em seu computador
- Comprima o conteúdo da pasta onde voce instalou o jogo em um arquivo chamado "showdomilhaovol3.zip". O conteúdo do arquivo deve conter a seguinte estrutura:
<P align='center'><img width="197" height="479" alt="image" src="https://github.com/user-attachments/assets/859e88a1-c296-4210-8cdf-e173c5235c84" /></P>
Os arquivos ocx possuem as perguntas e respostas, enquanto as pastas "audios", "img", "sons" e "videos" possuem os arquivos que serão convertidos para serem usados no Dreamcast.

## Converta os Arquivos

Acesse o Google Colab em https://colab.research.google.com/drive/1WTADb1ngIkHgKqGyNduazW2eau4d5yXL#scrollTo=mdoQ9pdkI8cc e siga as instruções para obter o arquivo .cdi do jogo.

## Como Jogar

Show do Milhão não tem muitos segredos, a idéia é responder todas as perguntas sem errar, até ganhar o prêmio de 1 milhão de reais. Você pode acertar as perguntas, errar, pular, desistir, ou pedir ajuda.

- Tela inicial:
  <P align='center'><img width="320" height="240" alt="telainicial" src="https://github.com/user-attachments/assets/31292af3-bacb-4f00-b310-1c86d3f33167" /></P>

Na tela inicial há três opções: Jogar, Regras e Sair. Use o botão "A" para confirmar sua escolha.

Regras exibe um resumo básico das regras:
<p align='center'><img width="320" height="240" alt="regras" src="https://github.com/user-attachments/assets/f3a79a36-09c9-4a6e-868c-2d2bcc381eed" /></p>

Sair, volta para o menu inicial do Dreamcast.

Ao escolher Jogar, você deve escolher o assunto das perguntas. Se escolher "Todos", você enfrentará perguntas de todos os assuntos misturados.
<p align='center'><img width="320" height="240" alt="assuntos" src="https://github.com/user-attachments/assets/c8bf4fdc-ff9a-4fb0-8144-9b4ab4f74457" /></p>

Após escolher o assunto, você deverá entrar seu nome. Use o direcional para escolher as letras, o botão "A" para selecioná-las e o botão "B" para apagar a letra previamente escolhida. Cliquem em 'fim' para continuar.
<p align='center'><img width="320" height="240" alt="Screenshot 2026-11-22 at 5 41 01 PM" src="https://github.com/user-attachments/assets/762aac5d-a919-4c86-96fd-00e4c3958d48" /></p>

A próxima tela exibe a pontuação do do jogo. Se você tiver um VMU conectado em seu Dreamcast, a sua pontuação será salva toda vez que terminar um jogo, seja ganhando, perdendo, ou desistindo. Salvar a pontuação no VMU é algo experimental, então sugiro usar um VMU vazio para não correr riscos de corromper outros saves.

<P align='center'><img width="320" height="240" alt="Screenshot 2026-11-22 at 5 41 28 PM" src="https://github.com/user-attachments/assets/07a2d6fb-82a4-4c26-88ad-1e05ad6ca9fb" /></P>

## Diferenças

Eu fiz essa conversão jogando a versão original de PC, logo existem algumas diferenças de jogabilidade, sons, tempo, etc.:

- Não usa-se o mouse, e sim o controle.
- A tela para entrar o nome é nova, diferente do jogo original
- Os vídeos não ocupam a tela toda como no original, a qualidade deles são muito baixas e acho que ficam melhores menores.
- O contador de tempo que no original é um losango vermelho foi covertida para uma barra dourada.
- A opção de "zerar o placar" não foi implementada. Ao invés disso você pode apagar o save de seu VMU.

