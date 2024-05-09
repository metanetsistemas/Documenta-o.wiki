# Estoque
***
## Entradas
***
### Cálculo de custo e compra
**Considerar valor da diferença pago no boleto no custo**
> Caso essa opção esteja marcada, o sistema considera a diferença paga no boleto no custo, seja um valor acima da nota ou abaixo. Por exemplo: Valor da nota: R$10,00, Valor Pago: R$15,00. Neste exemplo o sistema irá considerar os R$5,00 no custo.
 **Obs** Esta configuração por padrão vem desabilitada.
>>![image](https://github.com/metanetsistemas/Documenta-o/assets/80850799/1bfe8169-14b2-45d6-a99c-28f395e72224)
***
**Considerar Crédito com PIS/COFINS no cálculo de custo**
> Caso está opção esteja marcada, o sistema irá considerar o crédito PIS/COFINS no calculo de custo caso tenha. O sistema sempre **DEBITA** o crédito do custo e não creditar.
***
**Considerar Crédito com ICMS no cálculo de custo**
> Caso está opção esteja marcada, o sistema irá considerar o crédito ICMS NORMAL no calculo do custo caso tenha. O sistema sempre **DEBITA** o crédito do custo e não credita.
### Considerações Sobre o Custo
> Toda nota que tiver itens que contém ICMS ST, ICMS ST FCP e a situação tributária for diferente de 60 o sistema irá creditar este valor no custo. Esta regra pode ser validada na procedure PC_OperacaoCalculoPrecoCustoMercadoria
