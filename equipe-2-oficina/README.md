# Equipe 2: Oficina AutoCerto

**Nome do time:** ____________________

| Nome | Usuário do GitHub |
| --- | --- |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

## O cenário

O sistema da Oficina AutoCerto hoje é uma planilha. Rode o `00_planilha.sql` no MySQL: ele cria o banco `normalizacao_oficina` com 3 tabelas que reproduzem a planilha (também em `planilha.xlsx`).

| Tabela | O que guarda |
| --- | --- |
| `planilha` | Cada linha é um serviço feito em uma ordem de serviço (OS). Cada OS é de um veículo; cada veículo tem um dono. |
| `planilha_fnbc` | Regra: em cada OS, cada especialidade tem um único mecânico responsável; cada mecânico tem uma única especialidade. |
| `planilha_4fn` | Cada mecânico tem vários cursos e trabalha em vários turnos, sem relação entre curso e turno. |

> Apague as instruções entre colchetes e preencha cada seção.

## 1. Anomalias

[Usando linhas reais da `planilha`, dê um exemplo de cada anomalia.]

| Anomalia | Exemplo na planilha |
| --- | --- |
| Inserção |  |
| Exclusão |  |
| Modificação |  |

## 2. Dependências funcionais da `planilha`

| Determinante | Determina | Tipo (total, parcial ou transitiva) |
| --- | --- | --- |
|  |  |  |

**Chave primária da `planilha`:** [ ]

## 3. Normalização passo a passo

**1FN:** [o que não era atômico e como ficou]

**2FN:** [quais dependências parciais e como ficou]

**3FN:** [quais dependências transitivas e como ficou]

**Esquema final em 3FN:** [Tabela(atributos), com PK sublinhada ou em negrito e FK indicada]

## 4. FNBC: `planilha_fnbc`

- Chaves candidatas: [ ]
- Dependência que viola a FNBC: [ ]
- Decomposição: [ ]

## 5. 4FN: `planilha_4fn`

- Dependências multivaloradas: `mecanico` <=> `curso` e `mecanico` <=> `turno` (cada mecânico possui vários cursos e trabalha em vários turnos de forma independente, gerando combinações redundantes na mesma tabela).
- Decomposição:
  - `mecanico_curso` (**mecanico**, **curso**) — PK composta: `(mecanico, curso)`
  - `mecanico_turno` (**mecanico**, **turno**) — PK composta: `(mecanico, turno)`

## 6. Modelagem

### 6.1 Modelo conceitual (Peter Chen)

[Entidades, atributos (identificador sublinhado; multivalorado com elipse dupla), relacionamentos com nome e cardinalidade (mín, máx).]

![Modelo conceitual](modelo_conceitual.png)

### 6.2 Modelo lógico (James Martin, pé de galinha)

[Todas as tabelas finais com seus atributos, PK e FK, e as linhas de relacionamento com a cardinalidade nas pontas.]

![Modelo lógico](modelo_logico.png)

## 7. Dicionário de dados

Preencha o arquivo [`dicionario_dados.md`](dicionario_dados.md) com **todas** as tabelas finais.

## 8. Prova de junção sem perda

[Cole aqui o resultado do `03_prova_sem_perda.sql`: para cada planilha, linhas da original, linhas da reconstruída, faltando = 0 e sobrando = 0.]

```
(cole o resultado)
```

## 9. Desafio: uma decomposição errada

- **Duas tabelas da decomposição errada de `planilha_fnbc`:**
  - `os_especialidade` (**num_os**, **especialidade**)
  - `especialidade_mecanico` (**especialidade**, **mecanico**)

- **Consulta de junção (`JOIN`):**
  ```sql
  SELECT
      oe.num_os,
      oe.especialidade,
      em.mecanico
  FROM os_especialidade oe
  JOIN especialidade_mecanico em
      ON oe.especialidade = em.especialidade;

  ```
- **Linhas falsas (tuplas espúrias):** gera **2 linhas falsas** (retorna 10 linhas no total contra as 8 linhas originais da `planilha_fnbc`). Como a especialidade `'Freios'` possui dois mecânicos distintos em ordens de serviço diferentes (`5002` com `'Igor'` e `5004` com `'Gabriel'`), a junção apenas por `especialidade` cria as duas combinações inexistentes: `(5002, 'Freios', 'Gabriel')` e `(5004, 'Freios', 'Igor')`.
