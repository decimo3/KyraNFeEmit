# Corrigido erro causado por excessão esquecida para município do Rio de Janeiro

O programa checava os valores de ISS na página emissão caso houver cota na planilha `Cota de Impostos Estruturados.xls`.

Isso causava erro devido as nova regra de preenchimento do ISS.
