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

![Imagem 1](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/1.png)


## Configuração dos Dispositivos

![Imagem 2](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/2.png)

Os computadores na rede de classe A foram configurados para a rede 10.0.0.0/8, com os IPs de 10.0.0.2 a 10.0.0.11:

![Imagem 3](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/3.png)

Os computadores na rede de classe B foram configurados para a rede 172.16.0.0/16, com os IPs de 172.16.0.2 a 172.16.0.11:

![Imagem 4](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/4.png)

Os computadores na rede de classe C foram configurados para a rede 192.168.0.0/24, com os IPs de 192.168.0.2 a 192.168.0.6:

![Imagem 5](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/5.png)

Para conectar as três redes foi utilizado um roteador, o qual vai funcionar como o gateway. Cada rede se conecta ao roteador em uma porta, de acordo com a seguinte configuração.

- Configuração do roteador para a rede de classe A
![Imagem 6](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/6.png)


- Configuração do roteador para a rede de classe B

![Imagem 7](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/7.png)

- Configuração do roteador para a rede de classe C
![Imagem 8](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/8.png)


## Testes e Validação

O famoso comando ping foi utilizado para testar a comunicação entre os computadores da rede assim como o modo de simulação do próprio Packet Tracer. A realização desses testes deu-se utilizando a máquina 10.0.0.2 para os computadores das redes de classe A, B e C. Os resultados desses teste são mostrados abaixo:

- Resultado do ping nos computadores da rede de classe A

![Imagem 9](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/9.png)

- Resultado do ping nos computadores da rede de classe A para classe B

![Imagem 10](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/10.png)

- Resultado do ping nos computadores da rede de classe A para classe C

![Imagem 41](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/41.png)



- Resultado do ping nos computadores da rede de classe B

![Imagem 11](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/11.png)

- Resultado do ping nos computadores da rede de classe B para classe A

![Imagem 12](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/12.png)
- Resultado do ping nos computadores da rede de classe B para classe C

![Imagem 13](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/13.png)

- Resultado do ping nos computadores da rede de classe C

![Imagem 14](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/14.png)

- Resultado do ping nos computadores da rede de classe C para classe A

![Imagem 15](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/15.png)

- Resultado do ping nos computadores da rede de classe C para classe B

![Imagem 16](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/16.png)


#### No modo simulação do Packet Tracer: <br>

[![Vídeo 1](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video1.mp4)](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video1.mp4)

https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/899132a8-9108-4f9b-9a09-8c936bb8dc2a


[![Vídeo 2](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video2.mp4)](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video2.mp4)


[![Vídeo 3](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video3.mp4)](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video3.mp4)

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
- 1 Switch com no mínimo 17 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE).
- 2 Wireless Router.
- 1 Servidor DHCP e FTP.

O padrão dos dispositivos atuais é Gigabit, porém iremos trabalhar com o padrão fornecido pela Cisco, mas isso acontecerá somente na simulação. Pois para uma comunicação mais veloz deve se usar Gigabit.

## Configuração dos Dispositivos

![Imagem 17](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/17.png)

Os computadores (PC) na rede de classe A foram configurados para a rede 9.0.0.0/24, com os IPs dinamicos partindo do 9.0.0.4 até 510 endereços disponíveis.

![Imagem 18](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/18.png)

Para os notebooks, de classe B, duas redes foram criadas: 130.50.0.0/16 para a primeira sala e a rede 131.50.0.0/15 para a segunda sala. Veja um exemplo de configuração de IP em cada uma das redes:

![Imagem 19](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/19.png)


![Imagem 20](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/20.png)

A autenticação dos notebooks nessas redes pela configuração dos wireless router, sendo um deles destinado para cada sala. Na primeira sala, a configuração foi:

![Imagem 21](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/21.png)

Já na segunda sala:

![Imagem 22](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/22.png)


A fim de interconectar as duas redes, foi utilizado o gateway. Seguindo a configuração a seguir:
Gateway classe A do prédio 2:

![Imagem 24](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/24.png)

Rede entre os gateways, gateway prédio 2:

![Imagem 25](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/25.png)

Tabela Rip do Gateway do prédio 2:

![Imagem 26](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/26.png)

Gateway classe A prédio 1:

![Imagem 27](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/27.png)

Gateway classe B prédio 1:

![Imagem 28](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/28.png)

Gateway classe B prédio 1:

![Imagem 29](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/29.png)

Rede entre os gateways, gateway prédio 1:

![Imagem 30](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/30.png)

Tabela RIP gateway prédio 1:

![Imagem 31](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/31.png)

## Testes e Validação

Assim como na primeira parte deste projeto o comando ping foi utilizado para testar a comunicação entre os computadores assim como o modo de simulação do próprio Packet Tracer. Foi utilizada o laptop 130.50.0.101 do prédio 2 para testar a conexão com as máquinas do prédio de diferentes redes e com uma máquina do prédio 2. Os resultados desses teste são mostrados abaixo:


- Ping Laptop da primeira sala para o PC do prédio 2:

![Imagem 32](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/30.png)

- Ping do PC do prédio 2 para a primeira sala de wi-fi:

![Imagem 33](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/33.png)

Verificamos que pingar do PC do prédio 2 não é viável.

- Ping do PC do prédio 2 para rede Classe A do prédio 1:

![Imagem 34](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/34.png)


- Ping do PC do prédio 2 para rede Classe B do prédio 1:

![Imagem 35](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/35.png)


- Ping do PC do prédio 2 para rede Classe C do prédio 1:

![Imagem 36](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/36.png)


- FTP do PC do prédio 2

![Imagem 37](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/37.png)


- Verifição do recebimento do arquivo no servidor

![Imagem 38](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/38.png)


- Fazer o requerimento na rede classe C do prédio 1 do arquivo recentemente enviado ao servidor:
![Imagem 39](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/39.png)



#### No modo simulação do Packet Tracer:
Simulação da primeira sala wifi com PC prédio 2:

[![Vídeo 4](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video4.mp4)](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video4.mp4)

Simulação da primeira sala wifi com PC da rede classe C do prédio 1:

[![Vídeo 5](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video5.mp4)](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video5.mp4)

Simulação da primeira sala wifi com PC da rede classe B do prédio 1:

[![Vídeo 6](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video6.mp4)](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video6.mp4)

Simulação da primeira sala wifi com PC da rede classe A do prédio 1:

[![Vídeo 7](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video7.mp4)](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/video7.mp4)



## Resultados e Conclusões

Os testes indicaram que a configuração de ambas as redes está operando de maneira satisfatória, sem ocorrência de perda de dados e com tempos de resposta consistentemente rápidos. Isso evidencia que a implementação do roteamento e da interconexão entre as redes foi executada com sucesso. A única questão identificada está relacionada à incapacidade de estabelecer a conexão dos notebooks do novo prédio com os demais hosts da rede.

A eficácia das simulações e configurações realizadas fica evidenciada pelo funcionamento sem grandes contratempos das redes distintas. Essa experiência prática representou um aprendizado valioso.

O projeto final ficou assim:
![Imagem 40](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/blob/main/40.png)

# Anexos
[Arquivo do projeto completo](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/raw/main/Lucasfrazao.pkt)

