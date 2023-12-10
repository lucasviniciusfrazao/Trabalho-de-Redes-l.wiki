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
- 1 Switch com no mínimo 17 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE).
- 2 Wireless Router.
- 1 Servidor DHCP e FTP.

O padrão dos dispositivos atuais é Gigabit, porém iremos trabalhar com o padrão fornecido pela Cisco, mas isso acontecerá somente na simulação. Pois para uma comunicação mais veloz deve se usar Gigabit.

## Configuração dos Dispositivos

![2023-12-10_14h56_36](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/f8cc07df-dfac-42f0-bba2-7d214f30bfd5)

Os computadores (PC) na rede de classe A foram configurados para a rede 9.0.0.0/24, com os IPs dinamicos partindo do 9.0.0.4 até 510 endereços disponíveis.

![2023-12-10_15h03_10](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/a95e33a9-e9dd-480c-9e10-789db882bdad)

Para os notebooks, de classe B, duas redes foram criadas: 130.50.0.0/16 para a primeira sala e a rede 131.50.0.0/15 para a segunda sala. Veja um exemplo de configuração de IP em cada uma das redes:
![2023-12-10_15h05_22](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/751e9707-dc22-4cc6-85d8-9991682d36f2)
![2023-12-10_15h05_34](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/c2e5d151-4963-4722-aeb9-62e1277d951c)

A autenticação dos notebooks nessas redes pela configuração dos wireless router, sendo um deles destinado para cada sala. Na primeira sala, a configuração foi:
![2023-12-10_15h07_26](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/a44574c8-3a0b-4e99-9cca-7bea4b7ebe05)

Já na segunda sala:
![2023-12-10_15h07_40](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/820174c5-e3ca-4a22-a12a-0b870b66149c)


<img width="600" src="https://github.com/adrianmouzinho/cisco-packet-tracer/blob/main/assets/wireless-sala-2-2.png" alt="Configuração de wireless router" />

A fim de interconectar as duas redes, foi utilizado o gateway. Seguindo a configuração a seguir:
Gateway classe A do prédio 2:
![2023-12-10_15h13_25](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/732a226e-118c-475a-a2d4-abea807a4373)

Rede entre os gateways, gateway prédio 2:
![2023-12-10_15h13_31](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/d8807527-1e7c-4a32-9fae-6225b8492917)

Tabela Rip do Gateway do prédio 2:
![2023-12-10_15h13_41](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/b0b30fcf-fe77-4376-bc27-65e5bfdb503b)

Gateway classe A prédio 1:
![2023-12-10_15h13_53](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/d240a917-308f-4b5f-bfae-b45485e687c8)

Gateway classe B prédio 1:
![2023-12-10_15h13_58](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/3005babd-f15c-40ec-9b4f-cc6df57c11a8)

Gateway classe B prédio 1:
![2023-12-10_15h14_02](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/df871a43-902d-4cef-8bf4-237b79d4467a)

Rede entre os gateways, gateway prédio 1:
![2023-12-10_15h14_06](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/6baed074-193d-4284-af29-930b8ce931f4)

Tabela RIP gateway prédio 1:
![2023-12-10_15h19_39](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/e4d31b95-5fe9-429a-9254-27fb840a2e85)

## Testes e Validação

Assim como na primeira parte deste projeto o comando ping foi utilizado para testar a comunicação entre os computadores assim como o modo de simulação do próprio Packet Tracer. Foi utilizada a máquina 10.0.1.3 do prédio 1 para testar a conexão com as máquinas das outras redes e com uma máquina do prédio principal. Os resultados desses teste são mostrados abaixo:
PC PRÉDIO 2
PINGA WIFI 1
PINGA WIFI 2
PING PC A PRÉDIO 1
PING PC B PRÉDIO 1
PING PC C PRÉDIO 1
FTP PRÉDIO CLASSE C COM PRÉDIO 2 CLASSE A

- Ping Laptop da primeira sala para o PC do prédio 2:
![2023-12-10_15h32_11](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/a904ea7a-ff87-4e15-b528-0026752599c1)

- Ping do PC do prédio 2 para a primeira sala de wi-fi:
![2023-12-10_15h29_01](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/ebec9cc4-9ec0-4b3e-bfce-f21027d233ec)
Verificamos que pingar do PC do prédio 2 não é viável.

- Ping do PC do prédio 2 para rede Classe A do prédio 1:
![2023-12-10_15h35_17](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/67230da8-f6b1-49bd-8499-47bb8a50405e)

- Ping do PC do prédio 2 para rede Classe B do prédio 1:
![2023-12-10_15h36_35](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/fdac8925-6d57-4fbe-9bef-63a91a0ca07b)

- Ping do PC do prédio 2 para rede Classe C do prédio 1:
![2023-12-10_15h38_00](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/1ca58657-71d9-4e7a-b0cd-01e0a08f92c4)

- FTP do PC do prédio 2
![2023-12-10_15h40_33](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/c79c2ec5-9b9a-432e-af0c-fbfb753c5446)

- Verifição do recebimento do arquivo no servidor
![2023-12-10_15h42_03](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/870a6927-591d-4198-87c8-957622cdbdfd)

- Fazer o requerimento na rede classe C do prédio 1 do arquivo recentemente enviado ao servidor:
![2023-12-10_15h45_48](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/823ac05a-0e8e-4374-aecc-63fdc1c6f990)


#### No modo simulação do Packet Tracer:
Simulação da primeira sala wifi com PC prédio 2:

https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/1adc70be-62ec-4cff-9557-c1bb2e7084cf

Simulação da primeira sala wifi com PC da rede classe C do prédio 1:

https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/45565644-f05d-4b8b-9d08-f42ec230d919

Simulação da primeira sala wifi com PC da rede classe B do prédio 1:

https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/4974a8d5-4d45-4b32-aa6f-04965f0961d1

Simulação da primeira sala wifi com PC da rede classe A do prédio 1:

https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/87a3dd8e-90c2-4467-ad5d-9515774054c7



## Resultados e Conclusões

Os testes indicaram que a configuração de ambas as redes está operando de maneira satisfatória, sem ocorrência de perda de dados e com tempos de resposta consistentemente rápidos. Isso evidencia que a implementação do roteamento e da interconexão entre as redes foi executada com sucesso. A única questão identificada está relacionada à incapacidade de estabelecer a conexão dos notebooks do novo prédio com os demais hosts da rede.

A eficácia das simulações e configurações realizadas fica evidenciada pelo funcionamento sem grandes contratempos das redes distintas. Essa experiência prática representou um aprendizado valioso.

O projeto final ficou assim:
![2023-12-10_16h31_59](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/assets/104036614/0a4583ed-a572-4aca-98a5-15f845176046)

# Anexos
[Arquivo do projeto completo](https://github.com/lucasviniciusfrazao/Trabalho-de-Redes-l/raw/main/Lucasfrazao.pkt)

