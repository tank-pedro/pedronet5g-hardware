# ALERTA — esquema elétrico do carregador não validado

O arquivo `pedronet5g_solar_charger.kicad_sch` desta pasta tem possíveis erros de ligação e **não deve ser usado para montagem ou energização**. Em particular, no rascunho o indutor está ligado diretamente a BAT_P, contornando o resistor de medição de corrente, e SRN não está ligado ao lado da bateria conforme função de medição. A rede deve ser revista integralmente contra o datasheet e o esquema de referência da TI; outros erros podem existir. Nenhum teste ERC ou simulação foi feito. Informações anteriores que sugeriam que o esquema estava pronto estavam incorretas.

O `pedronet5g_arquitetura.kicad_sch` é somente um diagrama funcional, não um esquema elétrico: sem pinos, sem valores, sem netlist para fabricação. CM4 e RM520N-GL são candidatos, não escolhas finais. O caminho do sistema para alimentar a carga durante carregamento, a compatibilidade do BMS, seleção dos conversores, interfaces USB/SIM e RF exigem projeto e revisão próprios.

Fonte: https://www.ti.com/lit/pdf/sluu444 — guia da placa de avaliação, item 3.5 e figura 8; https://www.ti.com/lit/ds/symlink/bq24650.pdf
