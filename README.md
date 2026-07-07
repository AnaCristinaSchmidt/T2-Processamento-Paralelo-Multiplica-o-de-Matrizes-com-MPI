# Multiplicação de Matrizes com Go + MPI

## Execução

### 1. Clonar o repositório

```bash
git clone <url-do-repositorio>
cd <nome-do-repositorio>
```

### 2. Configurar o ambiente

```bash
source setup.sh
```

### 3. Compilar

```bash
go build -o parallel
```

---

## Execuções

### Execução 2 (2 processos)

```bash
salloc -N 1 -n 2
mpirun -np 2 ./parallel
```

### Execução 3 (4 processos)

```bash
salloc -N 1 -n 4
mpirun -np 4 ./parallel
```

### Execução 4 (8 processos)

```bash
salloc -N 1 -n 8
mpirun -np 8 ./parallel
```

### Execução 5 (16 processos - 1 nó)

```bash
salloc -N 1 -n 16
mpirun -np 16 ./parallel
```

### Execução 6 (16 processos - 2 nós)

```bash
salloc -N 2 -n 16
mpirun -np 16 ./parallel
```

### Execução 7 (32 processos - 1 nó)

```bash
salloc -N 4 -n 16
mpirun -np 16 ./parallel
```

### Execução 8 (32 processos - 2 nós)

```bash
salloc -N 2 -n 32
mpirun -np 32 ./parallel
```
