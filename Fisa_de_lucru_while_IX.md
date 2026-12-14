# Anexa 1 – Fișă de lucru: Instrucțiunea while

**Numele și prenumele elevului:** ___________________________________ &nbsp;&nbsp; **Clasa:** __________

## 1. Urmărește execuția

Completează tabelul pentru fiecare valoare inițială a lui x. Ce se afișează și de câte ori se execută corpul buclei?

Programul Python este același pentru ambele valori:

```python
while x > 0:
    print(x)
    x = x - 2
```

| x inițial | Valori afișate | Nr. de repetări |
|:---------:|----------------|-----------------|
| 5         |                |                 |
| 0         |                |                 |

## 2. Numărătoare inversă

Se citește un număr natural n ≥ 1. Completează programul pentru a afișa numerele de la n la 1, fiecare pe câte o linie. Pentru n = 3 se afișează, în ordine, 3, 2, 1.

```python
n = int(input())
while __________:
    print(n)
    n = __________
```

## Probleme de rezolvat

*Pentru problemele 3–6, scrie algoritmul în pseudocod, apoi implementează-l în Python. Fiecare valoare de intrare se citește de pe o linie separată.*

### 3. Numere pare

Se citește un număr natural n ≥ 2. Afișează, în ordine crescătoare, toate numerele pare de la 2 la n inclusiv, fiecare pe câte o linie. Pentru n = 7 se afișează, în ordine, 2, 4, 6.

**Algoritm pseudocod:**

```text






```

**Program Python:**

```python






```

### 4. Temperaturi negative

Se citește un număr natural n ≥ 1, apoi n temperaturi întregi. Afișează numărul temperaturilor strict mai mici decât zero. Pentru n = 5 și temperaturile −2, 0, 3, −5, −1 se afișează 3.

**Algoritm pseudocod:**

```text






```

**Program Python:**

```python






```

### 5. Suma până la zero

Se citesc numere naturale până la întâlnirea valorii 0. Afișează suma numerelor citite înainte de 0. Dacă prima valoare este 0, afișează 0. Pentru valorile 8, 3, 6, 0 se afișează 17.

**Algoritm pseudocod:**

```text






```

**Program Python:**

```python






```

### 6. Pagini de citit

Se citește numărul de pagini ale unei cărți, apoi câte pagini își propune Ana să citească în fiecare zi. Toate valorile sunt întregi pozitive. Afișează numărul de zile necesare pentru a termina cartea. Pentru o carte de 50 de pagini și planul zilnic 12, 15, 18, 10 se afișează 4. Verifică și pentru o carte de 50 de pagini citită în două zile, câte 25 de pagini pe zi.

**Algoritm pseudocod:**

```text






```

**Program Python:**

```python






```

---

*Sursa: manualul Intuitext de Informatică pentru clasa a IX-a, Unitatea 2, p. 35–36.*
