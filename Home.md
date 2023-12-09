<div align="center">
<div style="display: flex;">
  <img height="200" src="https://noticiasconcursos.com.br/wp-content/uploads/2018/09/ifma.jpg" alt="Logo do IFMA" />
  <table>
    <tr><td>Instituto Federal de Educação, Ciência e Tecnologia do Maranhão</td></tr>
    <tr><td>Curso: Ciência da Computação</td></tr>
    <tr><td>Turma: BCC-VI</td></tr>
    <tr><td>Disciplina: Redes de Computadores I</td></tr>
    <tr><td>Professor: <a href="https://github.com/agenteph">Paulo Henrique S. Barbosa</a></td></tr>
    <tr><td>Aluno: Lucas Vinícius Rodrigues Frazão</td></tr>
  </table>
</div>
</div>

# Introdução

Neste documento, pretendo registrar o projeto de simulação de rede realizado como parte integrante da disciplina de Redes de Computadores I, inserida no currículo do curso de Ciência da Computação no Instituto Federal do Maranhão. Sob a orientação do professor Paulo Henrique, o propósito principal é oferecer uma vivência prática na configuração e administração de uma rede de computadores. A ferramenta escolhida para esta experiência é o Cisco Packet Tracer, proporcionando a oportunidade de aplicar de maneira prática os conceitos absorvidos durante o curso de Redes de Computadores I.

# Questão 1

Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam conectados em rede com internet. Diante de problema, contratou você que é o responsável por tecnologia para organizar e montar toda a rede! 

O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a você o que é preciso para que ele possa montar toda a rede e também confirmou que quer todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede rápida para transferir muitos arquivos.

Notas importantes que devem ser tomadas:
- Quais os equipamentos necessários?
- Qual o tipo de cabo que deve ser usado para este tipo de rede?
- Qual sistema operacional as máquinas utilizarão?
- Qual a configuração de rede que cada máquina deve possuir?

Tome nota:
1. A rede deverá ter endereços LAN das três classes: 
  - Rede 1: 10 computadores de classe A; 
  - Rede 2: 10 computadores de classe B; 
  - Rede 3: 5 computadores de classe C.
2. Interligar as redes com 2 HUB's e 3 Switch's;
3. Realizar os testes de Ping entre todos os computadores e descrever os resultados (Resposta ou Tempo Esgotado);
4. Entre em modo simulação, realize os testes de Ping entre todos os computadores e descrever os resultados.

## Infraestrutura da Rede

- 25 PCs Windows com uma placa de rede para conexão Fast Ethernet (PT-HOST-NM-1CFE).
- 3 Switches com no mínimo 10 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE).
- 2 Hubs com no mínimo 4 portas para conexão Fast Ethernet (PT-REPEATER-NM-1CfE).
- 1 Roteador com no mínimo três placas de rede para conexão Fast Ethernet (PT-ROUTER-NM-1AM) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FGE).

O padrão dos dispositivos atuais é Gigabit, porém iremos trabalhar com o padrão fornecido pela Cisco, mas isso acontecerá somente na simulação. Pois para uma comunicação mais veloz deve se usar Gigabit.

![print1](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/ea557f64-096d-41a3-befc-e7a2d0c35407)


## Configuração dos Dispositivos

![print2](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/12f8006a-7562-4dab-81f9-0aa628f57813)

Os computadores na rede de classe A foram configurados para a rede 10.0.0.0/8, com os IPs de 10.0.0.2 a 10.0.0.11:

![print3](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/aa12af2c-134c-40ca-ba41-ae773ebadd53)

Os computadores na rede de classe B foram configurados para a rede 172.16.0.0/16, com os IPs de 172.16.0.2 a 172.16.0.11:

![print4](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/3ebcb7e8-1830-4167-a3a3-9ec274121ea8)

Os computadores na rede de classe C foram configurados para a rede 192.168.0.0/24, com os IPs de 192.168.0.2 a 192.168.0.6:

![print5](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/2d46c265-b18c-4210-912b-66d683af2e7e)

Para conectar as três redes foi utilizado um roteador, o qual vai funcionar como o gateway. Cada rede se conecta ao roteador em uma porta, de acordo com a seguinte configuração.

- Configuração do roteador para a rede de classe A
![print6](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/91fd97a0-5dd4-4413-a0f7-781b65705337)


- Configuração do roteador para a rede de classe B

![print7](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/762e8e55-e21a-43e9-84f2-88af2eeeb43b)

- Configuração do roteador para a rede de classe C
![print8](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/73d91312-f5b4-478d-b077-c6dc4ace93c3)


## Testes e Validação

O famoso comando ping foi utilizado para testar a comunicação entre os computadores da rede assim como o modo de simulação do próprio Packet Tracer. A realização desses testes deu-se utilizando a máquina 10.0.0.2 para os computadores das redes de classe A, B e C. Os resultados desses teste são mostrados abaixo:

- Resultado do ping nos computadores da rede de classe A
![2023-12-09_10h32_39](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/64eebbe0-36a1-466a-8a06-490af42cc751)
- Resultado do ping nos computadores da rede de classe A para classe B
![2023-12-09_10h35_14](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/fd11a437-af0b-4b5d-86e7-a4f8b924beb4)
- Resultado do ping nos computadores da rede de classe A para classe C
![2023-12-09_10h35_29](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/b6f0a70c-aa47-4185-88d7-7ba08c29192f)



- Resultado do ping nos computadores da rede de classe B
![2023-12-09_10h38_02](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/09324709-0937-43b7-9f55-0a0cdbd53101)
- Resultado do ping nos computadores da rede de classe B para classe A
![2023-12-09_10h38_51](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/dada5a24-ae24-4e99-bcec-3077d99d5e51)
- Resultado do ping nos computadores da rede de classe B para classe C
![2023-12-09_10h39_01](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/18b2a876-1675-42b8-b99d-e30dac32df81)

- Resultado do ping nos computadores da rede de classe C
![2023-12-09_10h41_10](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/d5b8f022-321f-427d-b6b4-66dda2a72e31)
- Resultado do ping nos computadores da rede de classe C para classe A
![2023-12-09_10h42_05](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/26105e4c-9d90-4b85-8cf5-1f048b918b16)
- Resultado do ping nos computadores da rede de classe C para classe B
![2023-12-09_10h42_13](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/51b3e613-ec7a-4f02-a75f-f54f3a89589c)


#### No modo simulação do Packet Tracer: <br>

https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/bb0c832e-6efc-49dd-bec5-27f2d79ef27b


https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/bd9eaaf5-77f1-49bb-8ef8-7695413415be


https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/038182f5-9881-4ba8-afd3-668932f638cf

## Resultados e Conclusões

Os resultados dos testes de ping evidenciaram a solidez e eficácia da rede, destacando a ausência de perda de dados. O tempo médio de resposta revelou-se reduzido, sugerindo uma comunicação ágil e estável entre os dispositivos.

A consistência no desempenho ao longo de todos os testes valida a correta configuração da topologia de rede, atestando que tanto os endereços IP quanto as configurações de roteamento foram implementados de forma precisa.

# Questão 2

Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem filiais! E novamente o proprietário quer contar com você para ampliar a rede!!!

A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.

Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio.

Tome nota:

- Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores WiFi.
- Dos 20 computadores, 15 são computadores e 5 são por Wifi (notebooks).
- Dos 20 computadores, 15 com IP Classe A, e 5 com WiFi classe B.
- Realizar os testes de Ping entre todos os novos computadores e descrever os resultados (Resposta ou Tempo Esgotado).
- Entre em modo simulação, realize os testes de Ping entre todos os novos computadores e descrever os resultados.

## Requisitos da Rede

- 15 PCs Windows com uma placa de rede para conexão Fast Ethernet (PT-HOST-NM-1CFE).
- 5 notebooks Windows com uma placa de rede sem fio (Wi-Fi).
- 1 Switch com no mínimo 15 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE).
- 2 Access Point com uma porta para conexão Fast Ethernet (PT-REPEATER-NM-1CFE).
- 1 Roteador com no mínimo quatro placas de rede para conexão Fast Ethernet (PT-ROUTER-NM-1CFE) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FFE).

Observe novamente que todos os dispositivos na rede foram selecionados ou modificados para trabalharem no padrão Gigabit Ethernet.

<img height="300" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/dispositivos-2.png" alt="Dispositivos da rede do novo prédio" />

## Configuração dos Dispositivos

A topologia da rede foi modelada seguindo o padrão estrela, onde os switches e os wireless routers desempenharam o papel de pontos centralizadores para cada grupo de classes. Os PCs foram organizados e interligados via cabo direto enquanto os notebooks utilizaram o Wi-Fi, conforme decidido pelo proprietário da empresa EHNOIS.

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/topologia-2.png" alt="Topologia da rede do novo prédio" />

Os computadores (PC) na rede de classe A foram configurados para a rede 10.0.1.0/24, com os IPs de 10.0.1.3 a 10.0.1.17:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-a-2.png" alt="Endereçamento da rede de classe A do novo prédio" />

Para os notebooks, de classe B, duas redes foram criadas: 172.16.1.0/24 para a sala de reunião 1 e a rede 172.17.1.0/24 para a sala de reunião 2. Veja um exemplo de configuração de IP em cada uma das redes:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-b1-2.png" alt="Endereçamento da rede de classe B" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rede-classe-b2-2.png" alt="Endereçamento da rede de classe B" />

A autenticação dos notebooks nessas redes deu-se pela configuração dos wireless routers, sendo um deles destinado para cada sala de reunião. Na sala 1, a configuração foi:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/wireless-sala-1-2.png" alt="Configuração de wireless router" />

Já na sala de reunião 2, temos:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/wireless-sala-2-2.png" alt="Configuração de wireless router" />

A fim de interconectar as três redes, foi usado um roteador, designado para operar como gateway. Cada rede se conecta a uma porta específica no roteador, seguindo a configuração a seguir:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router1-2.png" alt="Configuração do roteador do novo prédio" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router2-2.png" alt="Configuração do roteador do novo prédio" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router3-2.png" alt="Configuração do roteador do novo prédio" />

### Conectando a filial à Internet e à Matrix

A interligação da filial com o meio externo ocorreu através da configuração de IP entre ela e o provedor de internet. Portanto a placa de rede conectada ao provedor ficou assim:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router4-2.png" alt="Configuração do roteador do novo prédio" />

E na placa de rede do roteador do provedor conectada a filial:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router-provedor1-2.png" alt="Configuração do roteador do novo prédio" />

A interligação da matrix com o meio externo ocorreu através da configuração de IP entre ela e o provedor de internet. Portanto a placa de rede conectada ao provedor ficou assim:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router5-2.png" alt="Configuração do roteador do novo prédio" />

E na placa de rede do roteador do provedor conectada a matrix:

<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/router-provedor2-2.png" alt="Configuração do roteador do novo prédio" />

Para permitir a comunicação entre a matrix e a filial, é preciso adicionar as rotas no roteador da matrix, da filial e do provedor.

- Na matrix
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rotas1-2.png" alt="Configuração das rotas na matrix" />

- Na filial
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rotas2-2.png" alt="Configuração das rotas no novo prédio" />

- No provedor
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/rotas3-2.png" alt="Configuração das rotas no provedor" />

## Testes e Validação

Assim como na primeira parte deste projeto o comando ping foi utilizado para testar a comunicação entre os computadores assim como o modo de simulação do próprio Packet Tracer. Foi utilizada a máquina 10.0.1.6 (PC D1 do Prédio 2) para testar a conexão com as máquinas na rede da filial e com uma máquina do prédio principal. Os resultados desses teste são mostrados abaixo:

- Teste com os computadores do novo prédio
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping1-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping2-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping3-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping4-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping5-2.png" alt="Teste de conexão com o comando ping" />

- Teste com os notebooks do novo prédio
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping6-2.png" alt="Teste de conexão com o comando ping" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping7-2.png" alt="Teste de conexão com o comando ping" />

- Teste com um host do prédio principal
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/ping8-2.png" alt="Teste de conexão com o comando ping" />

#### No modo simulação do Packet Tracer:
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/simulador1-2.gif" alt="Teste de conexão com o modo simulação" />
<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/simulador2-2.gif" alt="Teste de conexão com o modo simulação" />

## Resultados e Conclusões

Os testes mostraram que a configuração das duas redes está funcionando bem. Não houve perda de dados e o tempo de resposta foi sempre rápido. Isso significa que a configuração de roteamento e interconexão entre as redes foi feita corretamente. O único problema foi que eu não consegui fazer com que os notebooks do novo prédio se conectem com os demais hosts da rede.

O fato de as redes diferentes estarem funcionando sem muitos problemas mostra que a simulação e configuração realizadas foram eficazes. Isso também foi uma experiência prática valiosa.

O projeto final ficou assim:
<img width="800" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/projeto-final.png" alt="Projeto final" />

# Anexos

[Arquivo do Projeto - Parte 1](https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/projeto-rede-parte1.pkt)<br>
[Arquivo do Projeto - Parte 2](https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/projeto-rede-parte2.pkt)