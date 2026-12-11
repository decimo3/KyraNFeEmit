# Atualizado programa para novo formato do formulário do Emissor Nacional devido NT009

Devido as mudanças no emissor nacional, foram necessárias algumas atualizações no robô:

1. O sistema agora seleciona 'Prestador/Fornecedor' no campo `Você irá emitir esta NFS-e como?`;
2. O preencimento dos campos abaixo, agora são realizados na página 'Serviço' ao invés de 'Valores':
    * Código de Situação Tributária - sempre com o valor `000 - Tributação integral`;
    * Código de Classificação Tributária - sempre com o valor `000001 - Situações tributadas`.
    > Os valores preenchidos permanescem os mesmos de antes, sem alteração!
3. O preenchimento dos campos abaixo foram desabilitados devido ao auto-preenchimento do sistema:
    * Há retenção do ISSQN pelo Tomador ou pelo Intermediário?
    * Informe abaixo por quem o imposto será retido
    > Os valores são preenchidos automaticamente de acordo com o sistema do Emissor Nacional!
4. Removida interação com o elemento `ISSQN.HaDeducaoReducao` devido a retirada do mesmo do formulário;
5. Adicionada seleção sempre 'Não' para o campo `Será aplicado algum tipo de ajuste à base de cálculo do ISSQN e/ou IBS/CBS?`;
6. Removida excessão do recolhimento do ISSQN para o município do 'Rio de Janeiro', independente do Código Base.
