# Adicionado exceção para recolhimento do ISS para o RJ

Foi adicionada regra para não recolher ISS no município do Rio de Janeiro, independente do Código Base Tributário, e independente do cliente, sobressaltando a declaração na planilha `Cota de Impostos Estruturados`.

As mudanças foram realizadas na interação com os campos `Há retenção do ISSQN pelo Tomador ou pelo Intermediário?` e `Será aplicado algum tipo de Dedução/Redução à base de cálculo do ISSQN?` que passarão a ser preechidos com "Não" caso o município da atividade seja "Rio de Janeiro" na página "Valores" do portal.

Além dessas interações, o valor do ISS será desconsiderado da checagem final, na página "Emissão", caso o município da atividade seja "Rio de Janeiro", para se adequar as alterações nos campos da página "Valores"
