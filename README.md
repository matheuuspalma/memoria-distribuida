# Prática 3 — Memória distribuída com MPI

Trabalho da disciplina **Programação de Aplicações de Alto Desempenho**.

O programa soma os quadrados de 0 até N-1 usando vários processos MPI. O rank 0
cria os dados e os distribui de forma cíclica; cada rank calcula apenas a sua
parte; o rank 0 reúne os subtotais com `gather()` e confere o resultado contra
uma soma sequencial.

## Como funciona

1. O rank 0 cria `list(range(n))` e divide com `valores[rank::total_processos]`.
2. `scatter()` entrega uma lista diferente a cada processo.
3. Cada processo calcula a soma dos quadrados dos seus próprios números.
4. `gather()` devolve `(rank, dados locais, subtotal)` ao rank 0.
5. O rank 0 soma os subtotais e compara com a soma sequencial.
6. `MPI.Wtime()` mede o intervalo entre barreiras.

## Requisitos

- Python 3.10+ (testado com 3.14.2)
- Runtime MPI (Microsoft MPI no Windows, Open MPI ou Intel MPI)
- `mpi4py` e `numpy`

```bash
python -m pip install -r requirements.txt
```

No Windows, instale o **Microsoft MPI** e confirme que `mpiexec` está no PATH.

## Como executar

```bash
# Quatro processos e 12 valores
mpiexec -n 4 python pratica3_memoria_distribuida.py --n 12

# Dois processos e 12 valores
mpiexec -n 2 python pratica3_memoria_distribuida.py --n 12

# Cinco processos e 13 valores
mpiexec -n 5 python pratica3_memoria_distribuida.py --n 13
```

## Resultados

| Processos | Valores | Partição | Total | Conferência | Tempo |
|---:|---:|---|---:|---|---:|
| 4 | 12 | 3 valores por rank | 506 | True | 0,000191 s |
| 2 | 12 | 6 valores por rank | 506 | True | 0,000103 s |
| 5 | 13 | 3, 3, 3, 2, 2 | 650 | True | 0,000250 s |

As saídas completas estão em `resultados/`. O tempo inclui a comunicação MPI e
não deve ser usado como benchmark: o volume de dados é didático.

## O que o código demonstra

- `MPI.COMM_WORLD` reúne os processos da execução.
- `Get_rank()` e `Get_size()` identificam cada processo e o total.
- `scatter()` e `gather()` são operações coletivas.
- Cada rank tem dados locais separados; não há memória compartilhada.
- A partição cíclica preserva todos os elementos quando N não é múltiplo do
  número de processos.
- O resultado global não depende da partição.

## Perguntas do roteiro

**O que muda quando se alteram os ranks, sem alterar os dados?**
Muda a partição e o tamanho dos subtotais; o total permanece o mesmo.

**Com `--n 13` e 5 processos, quem recebe o elemento adicional?**
O rank 2, porque 12 dividido por 5 deixa resto 2. Os ranks 0, 1 e 2 ficam com
três valores; os ranks 3 e 4 ficam com dois.

**E se trocar quadrado por cubo?**
A soma passa a ser dos cubos. Para 0 a 11, o total é 4356; para 0 a 12, é 6084.
A conferência sequencial continua válida.

## Estrutura

```
pratica3_memoria_distribuida.py
requirements.txt
resultados/
  p3_n4_n12.txt
  p3_n2_n12.txt
  p3_n5_n13.txt
README.md
LICENSE
```

## Licença

Este projeto está licenciado sob a **GNU General Public License v3.0**.
Consulte o arquivo [LICENSE](LICENSE).
