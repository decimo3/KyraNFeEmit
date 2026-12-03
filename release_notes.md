# Corrigido erro na seleção de valor do elemento VAL_DEDUCAO

A lógica de seleção do campo `Será aplicado algum tipo de Dedução/Redução à base de cálculo do ISSQN?` estava errada, ao selecionar "Não" somente se houvesse cota ISS e o estado não fosse "Rio de Janeiro". O mesmo foi trocado para selecionar sempre "Não".

Antes, na versão 1.2.0:

```python
# Traduzindo: se houver cota ISS, selecione "Não", caso contrário, não faça nada.
if data.cotas_impostos['ISS'] : handler.select_radio('VAL_DEDUCAO', 'CURTO', 1)
```

Antes, na versão 1.2.1:

```python
# Traduzindo: se houver cota ISS e o estado não for "Rio de Janeiro", selecione "Não", caso contrário, não faça nada.
if data.cotas_impostos['ISS'] and (data.municipio != 'Rio de Janeiro'): handler.select_radio('VAL_DEDUCAO', 'CURTO', 1)
```

Agora, na versão 1.2.2:

```python
# Traduzindo: sempre selecione "Não"
handler.select_radio('VAL_DEDUCAO', 'CURTO', 1)
```
