# Notas de corte do Sisu 2025 (e 2024) por curso — ampla concorrência, em CSV

Base aberta com as **6.863 opções de curso do Sisu 2025** (ampla concorrência), com nota de corte 2025, nota de corte 2024, vagas, inscritos, **pesos de cada área do ENEM** e notas mínimas exigidas por curso. Tudo em um CSV simples, pronto para Excel, Google Planilhas, Python ou R.

**Quer só saber em quais cursos a sua nota passa?** Use o simulador grátis feito com estes mesmos dados: **[Simulador Sisu (Luzemi)](https://luzemi.com/pt/enem/simulador-sisu/)** — você digita as 5 notas do ENEM e ele calcula a média com o peso de cada curso e compara com a nota de corte.

## De onde vêm os dados

Planilhas oficiais publicadas pelo Ministério da Educação na página de documentos do Sisu:

- MEC — documentos e relatórios do Sisu: https://www.gov.br/mec/pt-br/sisu/documentos
- `portal-sisu-sisu-2025-inscricoes-e-notas-de-corte.xlsx` (nota de corte 2025 e inscritos)
- `portal-sisu-2025-vagas-ofertadas.xlsx` (vagas, pesos e notas mínimas)
- `portal-sisu-sisu-2024-inscricoes-e-notas-de-corte.xlsx` (nota de corte 2024, quando o mesmo curso existia)

Nós só juntamos as três planilhas por curso, ficamos com a modalidade de **ampla concorrência** e tiramos colunas que não ajudam na consulta. Nenhum número foi estimado ou inventado.

## Correção em 17/12/2026

A coluna `nota_corte_2024` trazia, em 971 linhas, o corte de outro turno ou campus do mesmo curso. Agora cada linha compara o mesmo curso, turno e campus. Também corrigimos os pesos de 3 linhas. Se você baixou antes desta data, baixe de novo.

## Colunas

| Coluna | O que é |
|---|---|
| `instituicao`, `cidade`, `uf` | Sigla da instituição, cidade e estado do campus |
| `curso`, `grau`, `turno` | Curso, grau (Bacharelado, Licenciatura, Tecnológico, ABI) e turno |
| `peso_redacao` … `peso_natureza` | Peso de cada nota do ENEM no cálculo da média desse curso |
| `minimo_redacao` … `minimo_natureza` | Nota mínima exigida em cada área (vazio = sem mínimo) |
| `media_minima` | Média mínima exigida pelo curso (vazio = sem mínimo) |
| `nota_corte_2025` | Nota de corte final da ampla concorrência no Sisu 2025 (0 = não houve inscritos suficientes) |
| `vagas_2025` | Vagas de ampla concorrência ofertadas em 2025 |
| `nota_corte_2024` | Nota de corte do mesmo curso no Sisu 2024 (vazio = curso não encontrado em 2024) |
| `inscritos_2025` | Inscritos na ampla concorrência em 2025 |

## Como calcular a sua média para um curso

```
média = (redação × peso_redacao + linguagens × peso_linguagens + matemática × peso_matematica
         + humanas × peso_humanas + natureza × peso_natureza) ÷ (soma dos pesos)
```

Se a média for maior ou igual à `nota_corte_2025`, a sua nota teria passado nesse curso em 2025. A nota de corte muda todo ano: use como referência, não como garantia.

## Atenção

- Só **ampla concorrência**. As cotas (Lei 12.711/2012) têm notas de corte próprias, em geral menores.
- A nota de corte é a do fim do processo regular, sem a lista de espera.
- O Sisu 2027 vai usar as notas do ENEM 2026. Quando o MEC publicar as planilhas de 2026, atualizamos esta base.

## Licença

Dados públicos do MEC. Esta compilação é livre para usar, copiar e adaptar (CC BY 4.0): basta citar "MEC/Sisu, compilado por Luzemi (luzemi.com)".

Feito pela [Luzemi](https://luzemi.com/pt/enem/) · guias grátis sobre [como funciona o Sisu](https://luzemi.com/pt/guias/como-funciona-o-sisu-nota-e-pesos/) e [notas de corte](https://luzemi.com/pt/guias/notas-de-corte-sisu/).
