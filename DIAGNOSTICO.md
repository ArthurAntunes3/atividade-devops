# Diagnóstico

## Agente e modelo

OpenCode com o modelo DeepSeek V4.1 Flash (`deepseek-v4.1-flash-free`).

## Trecho do log entregue ao agente

```text
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/runner/work/atividade-devops/atividade-devops
collected 7 items

tests/test_descontos.py ....                                             [ 57%]
tests/test_relatorio.py .F.                                              [100%]

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
tests/test_relatorio.py:22: AssertionError
========================= 1 failed, 6 passed in 0.04s ==========================
##[error]Process completed with exit code 1.
```

## Causa apontada pelo agente

Em `loja/relatorio.py`, `data_do_pedido` usa `datetime.fromtimestamp(criado_em)` sem
informar fuso horário. Isso converte o instante usando o fuso local da máquina que executa o
código. Na máquina local (horário de Campina Grande, UTC-3) o teste passa, mas no runner do
GitHub Actions o fuso é UTC: o pedido de `2026-03-02 01:30 UTC` vira dia `2026-03-02`, quando
no horário da loja ainda era `2026-03-01 22:30`.

## A causa estava certa?

Sim. O teste representa um pedido às 22h30 de 1º de março no horário da loja usando o
instante UTC `2026-03-02 01:30`, e o log do runner mostra que o resultado foi `2026-03-02`.
Ao fixar a conversão para o fuso `America/Fortaleza`, o resultado passou a ser
`2026-03-01`, tanto localmente quanto no runner em UTC.

## Correção aplicada

Alterei `loja/relatorio.py` para converter o timestamp explicitamente no fuso da loja
(`ZoneInfo("America/Fortaleza")`), tornando o resultado independente do fuso da máquina.
Também adicionei `tzdata>=2024.1` em `requirements.txt` para garantir a base de fusos IANA
em máquinas que não a tenham instalada (por exemplo, Windows). Descartei configurar
`TZ=America/Fortaleza` no workflow do GitHub Actions, pois isso apenas mascararia o bug no
runner e o código continuaria errado em qualquer outra máquina fora do fuso da loja.
