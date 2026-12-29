# PedroNet5G Solar — hardware

Projeto privado de pesquisa: concentrar gestão de energia solar e conectividade celular 5G na mesma placa principal, para um futuro equipamento de internet em área rural.

**Estado: conceito inicial; não foi simulado, montado nem testado. Não fabricar ou energizar a partir deste documento.** Ainda não existem esquemático ou PCB prontos.

## Arquitetura proposta

Painel solar externo → proteção de entrada → carregador solar → bateria externa protegida → conversores de alimentação → processador/roteador + módulo 5G, na mesma placa principal.

- A bateria e o painel são externos; o módulo celular pode ser encaixado em conector M.2 na placa principal.
- O processador hospedeiro ainda precisa ser selecionado: ele terá de suportar a interface do modem, controle de SIM e software de rede. O modem sozinho não distribui Wi-Fi nem cria cobertura celular.
- O sistema deve se conectar à rede de uma operadora existente; depende de sinal, SIM/plano e compatibilidade. Não é uma estação-base 5G.

## Componentes candidatos, não uma BOM final

1. **TI BQ24650**: controlador de carga solar com regulação por ponto de tensão de entrada configurável. A TI especifica VCC de operação de 5 a 28 V; a tensão de circuito aberto do painel nas condições mais frias e os surtos devem ser verificados, não apenas a tensão nominal. Requer MOSFETs, indutor, resistores, sensor de temperatura e demais componentes externos. Fonte: https://www.ti.com/lit/ds/symlink/bq24650.pdf
2. **Quectel RM520N-GL**, candidato a modem 5G M.2 Key B, com interfaces USB e PCIe. A versão 1.0 de seu manual de hardware especifica alimentação de 3,135 a 4,4 V, nominal 3,7 V; a fonte precisa suportar os picos e manter a tensão dentro dos limites no conector. Fonte: https://forums.quectel.com/uploads/short-url/1zkjPRnxF5BZ2woox386baCZx4g.pdf
3. **Bateria e BMS**: química, tensão, capacidade, proteção contra curto, corrente, temperatura e perfil de carga ainda não definidos. A escolha condiciona o projeto do carregador.
4. **Processador/roteador, alimentação, SIM, antenas e conectores**: a escolher. Verificar homologação Anatel da combinação e regras aplicáveis no Brasil.

O manual do modem citado é uma referência inicial: conferir revisão vigente, variante, bandas da operadora, requisitos de pico, antenas e interface antes do projeto detalhado. Correção: a tensão nominal de 3,8 V mencionada anteriormente não é a especificação nominal deste RM520N-GL; o manual indica 3,7 V.

## Dimensionamento: exemplo, não recomendação de compra

Se o conjunto tiver consumo médio de 10 W por 24 h, serão 240 Wh por dia na carga. Em um cenário hipotético de 4 horas de sol pleno equivalentes/dia e rendimento global de 70%, a potência estimada do painel seria 240/(4 × 0,70) ≈ 86 W, antes de margem para dias nublados. O consumo real, irradiação local, temperatura, envelhecimento e perdas precisam ser medidos; não é tamanho final de painel. A bateria deve ser calculada separadamente com autonomia, eficiência e profundidade de descarga adequadas à química e ao BMS.

## Etapas antes de fabricar

- Definir ambiente, cobertura da operadora, tempo de autonomia, orçamento e bateria.
- Selecionar processador, modem e arquitetura de potência; estudar o manual vigente e os circuitos de referência.
- Criar esquemático e PCB no KiCad, revisar polaridade, proteção, alta corrente, RF e aquecimento; rodar ERC e DRC.
- Simular apenas o que houver modelos adequados; simulação não substitui testes físicos.
- Revisão por profissional de eletrônica; testes com fonte de bancada limitada antes de usar bateria/painel. Avaliar segurança, RF e homologação aplicável antes de uso ou divulgação como produto pronto.

**Privacidade:** repositório privado; nenhuma publicação no X foi feita.
