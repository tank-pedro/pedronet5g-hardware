# PedroNet5G Solar — esquemático de estudo (carregador BQ24650

Arquivo: `pedronet5g_solar_charger.kicad_sch` (KiCad 7/8/9). Gerado por `gerar_esquematico.py`.

## Como abrir no KiCad
1. Abra o KiCad → File → Open → selecione `pedronet5g_solar_charger.kicad_sch`
2. (Opcional) Tools → Annotate para renumerar.
3. NÃO rode ERC esperando placa pronta: blocos à direita são TBD e vários valores são do exemplo da TI.

## O que está desenhado (pinagem conferida TI SLUSA75B, VQFN-16)
U1 BQ24650 RVA16 (16 pinos nomeados) + J1 painel, F1 fusível, D1 TVS(TBD), R_VCC 10R,
C_VCC 1µF, divisores MPPT/VFB do exemplo BQ24650EVM (499k/36k ≈17,8V; 499k/100k ≈12,6V),
R_SENSE 0,02Ω (exemplo 2A), C em SRP/SRN, C_REGN 1µF, C_BTST 0,1µF, Q_HI/Q_LO MOSFETs TBD,
L1 indutor TBD, LEDs STAT1/STAT2 com R 10k, rede TS com NTC 103AT-2 TBD, J2 bateria+BMS TBD.
Conexões por labels de rede (SOLAR_FUSE, VCC, MPPSET, VFB, BAT_P, PH_NODE, GATE_HI/LO...).

## NÃO é fabricação
- TERM_EN→VREF conforme datasheet (habilita terminação) — confirmar na revisão.
- Buck 3,7V do modem, host CM4 e RM520N-GL: blocos rotulados TBD, pinagem NÃO inventada.
- Sem ERC/DRC, sem simulação, sem teste físico, sem homologação Anatel.
- Adulto responsável + profissional de eletrônica antes de energizar qualquer bateria/painel.

## Arquivos para visualização
- O `.kicad_sch` mostra o esquemático de estudo do carregador; não representa o sistema 5G completo.
- O `.kicad_pcb` é somente um contorno ilustrativo sem componentes nem trilhas, não é uma placa projetada.
- O `.kicad_pro` é um arquivo mínimo de projeto e não foi testado no KiCad Viewer ou no aplicativo KiCad.
