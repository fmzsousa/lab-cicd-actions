# lab-cicd-actions Questões Versão 5


1. Número da Issue e commit: Coloca o número da Issue que abriste e o commit com Closes #N. Na prática, isso ajuda imenso com equipas externas porque deixa tudo — pedido, código e validação — no mesmo sítio sem ninguém se perder em conversas soltas.
2. O que protegeu o site: Foi uma regra automática do fluxo, não uma conversa. Quando faltou o fecho da tag, o robô travou logo a publicação para não ir lixo para o ar.
3. Máquina e nuvem: O robô correu numa máquina virtual Ubuntu do GitHub, mas os comandos usados são bem simples e funcionariam igual numa máquina física qualquer.
4. Linha de espera: O needs faz a publicação esperar a verificação terminar. Em sistemas maiores, isto evita que algo saia publicado antes de ser testado.
5. Decisão de negócio: O disparo manual serve para publicar quando o negócio decide que faz sentido, mostrando que nem sempre se deve lançar coisas todos os dias só porque dá.
