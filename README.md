# Hora-hora — OEE Vacutainer

Aplicativo de gestão à vista (arquivo único, sem dependências) para o apontamento
de produção hora a hora da linha Vacutainer. Basta abrir o `index.html` no navegador.

## Funcionalidades

- **KPIs lado a lado no topo**: produção total, saldo da meta, OEE proporcional e tempo parado.
- **Aba “Hora a Hora”**: apontamento por faixa de horário. O campo fica **vermelho** assim que
  o valor lançado fica abaixo do plano e **verde** quando bate a meta — o acumulado usa a mesma
  cor, então não há colunas de status OK/NOK.
- **Aba “Ultra Resumo”**: o turno informa apenas quanto produziu; as paradas continuam
  sendo registradas e entram no relatório.
- **Aba “Paradas”**: lista consolidada do turno. Podem ser registradas **várias paradas na
  mesma hora**, cada uma com motivo, duração em minutos e observação.
- **Envio conforme o aparelho**: no **desktop** o relatório sai por **e-mail** (com a planilha
  hora a hora completa e assunto preenchido); no **celular**, como **mensagem de WhatsApp**.
  Dá para fixar o canal pelo seletor “Envio”, e o botão *Copiar Relatório* usa o mesmo formato.
- **Persistência local** (LocalStorage), separada por turno.

## Estrutura dos turnos

| Turno | Período | Blocos |
|-------|---------|--------|
| 1 | 06:00 – 14:30 | horas cheias + bloco final de 30 min (14:00 – 14:30) |
| 2 | 14:30 – 22:47 | primeiro bloco de 30 min (14:30 – 15:00), horas cheias e bloco final de 47 min (22:00 – 22:47) |

## Metas por produto

| Tubo | Nominal | Meta OEE |
|------|---------|----------|
| SST  | 72 pçs/h | 70,9% |
| EDTA | 90 pçs/h | 72,9% |

O plano de cada faixa é `nominal/60 × minutos do bloco × meta OEE`, arredondado.
