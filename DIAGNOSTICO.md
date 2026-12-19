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

O problema estava em loja/relatorio.py. A função data_do_pedido chamava datetime.fromtimestamp(criado_em) sem passar fuso, então o instante era convertido usando o fuso local da máquina que rodava o código. Na máquina local (Campina Grande, UTC-3) o teste passava. No runner do GitHub Actions, que roda em UTC, o pedido de 2026-03-02 01:30 UTC caía no dia 2026-03-02 — só que no horário da loja ainda era 2026-03-01 22:30.

## A causa estava certa?
Estava. O teste monta o pedido das 22h30 de 1º de março no horário da loja usando o instante UTC 2026-03-02 01:30, e o log do runner mostrava 2026-03-02 como resultado. Depois de fixar a conversão para America/Fortaleza, o resultado virou 2026-03-01 localmente e no runner em UTC.

## Correção aplicada

Troquei a conversão em loja/relatorio.py para usar ZoneInfo("America/Fortaleza") explicitamente, assim o resultado não depende mais do fuso da máquina. Também coloquei tzdata>=2024.1 no requirements.txt, porque em máquina sem base IANA instalada (Windows, por exemplo) o ZoneInfo não acha o fuso. Cheguei a considerar setar TZ=America/Fortaleza no workflow, mas isso só ia esconder o bug no runner, o código continuaria errado em qualquer máquina fora do fuso da loja.
