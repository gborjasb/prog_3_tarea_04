# Análisis de Complejidad de Algoritmos - Borjas Bernaola Marcelo

## Ejercicio 01
```cpp
void algorithm_A(int n) {
    int count = 0; // O(1)
    for (int i = 1; i <= n; i++) {
        // Ejecucion n veces
        for (int j = i; j <= n; j += i) {
            // Ejecucion p(i) veces -> iteraciones j = i, 2i, 3i, ..., ki donde ki <= n
            count++; // O(1)
        }
    }
}
```

Notar que $ki \leq n$ es decir $k \leq n/i$, entonces $k = 1, 2, 3, \ldots, \lfloor n/i \rfloor$, por lo tanto $p(i) = \lfloor n/i \rfloor$

Notar que $\lfloor n/i \rfloor \leq n/i$

Notar que $H_n = \sum_{i=1}^{n} \frac{1}{i} = O(\log n)$

**Complejidad:**

$$T(n) = O(1) + \sum_{i=1}^{n} p(i) \cdot O(1)$$

$$= \sum_{i=1}^{n} \lfloor n/i \rfloor \cdot O(1)$$

$$= \sum_{i=1}^{n} O(\lfloor n/i \rfloor)$$

$$= \sum_{i=1}^{n} O(n/i)$$

$$= O\left(\sum_{i=1}^{n} n \cdot \frac{1}{i}\right)$$

$$= O\left(n \cdot \sum_{i=1}^{n} \frac{1}{i}\right)$$

$$= O(n \cdot H_n)$$

$$= O(n \log n)$$

La serie armónica cumple el rol debido a que se realizan $n/i$ iteraciones aproximadamente, y en el sumatorio general aparece $\sum \frac{1}{i}$

## Ejercicio 02
```cpp
void algorithm_B(int n) {
    int count = 0; // O(1)
    for (int i = 1; i <= n; ++i) {
        // n iteraciones
        for (int j = 1; j <= n - i + 1; ++j) {
            // B(i) veces -> j = 1, 2, 3, ..., n - i + 1 -> B(i) = n - i + 1
            count++; // O(1)
        }
    }
}
```

**Complejidad:**

$$T(n) = O(1) + \sum_{i=1}^{n} B(i) \cdot O(1)$$

$$= O\left(\sum_{i=1}^{n} (n - i + 1)\right) \text{, varía desde } 1, 2, \ldots, n$$

$$= O\left(\sum_{i=1}^{n} i\right)$$

$$= O\left(\frac{n(n+1)}{2}\right)$$

$$= O(n^2)$$

## Ejercicio 03
```cpp
void algorithm_C(int n) {
    int i = n; // O(1)
    while (i > 1) {
        // O(1)
        i = i / 2; // O(1)
        // i = n/2^1 -> i = n/2^2 -> i = n/2^3 -> ... -> i = n/2^k -> k ejecuciones del bucle
        for (int j = 0; j < i; ++j) {
            // Bucle ejecutado i veces
            // operacion constante      // O(1)
        }
    }
}
```

Notar que la condición del bucle se mantendrá siempre y cuando $n/2^k \geq 1 \rightarrow \log_2(n) \geq k$, por lo tanto $k_{max} = \lceil \log_2(n) \rceil$

$i = n/2^j$

**Complejidad:**

$$T(n) = O(1) + \sum_{j=1}^{k} i \cdot O(1)$$

$$= O\left(\sum_{j=1}^{\lceil \log_2(n) \rceil} \frac{n}{2^j}\right)$$

$$= O(2n) = O(n), \text{ por el punto 2}$$

## Ejercicio 04
```cpp
void algorithm_D(int n) {
    int count = 0; // O(1)
    for (int i = 1; i <= n; ++i) {
        // n iteraciones
        int k = 1; // O(1)
        while (k < i) {
            // B(i) iteraciones
            count++; // O(1)
            k = k * 2; // O(1)
        }
    }
}
```

**Parte 1:**

Inicio $k = 1 = 2^0 \rightarrow k = 2^1 \rightarrow k = 2^2 \rightarrow \ldots \rightarrow k = 2^j$

Siempre se debe cumplir que $2^j < i \rightarrow j < \log_2(i)$ es decir $j_{max} = \lfloor \log_2(i) \rfloor$

$B(i) = \lfloor \log_2(i) \rfloor + 1$ iteraciones

**Parte 2 y 3:**

$$T(n) = O(1) + \sum_{i=1}^{n} [O(1) + B(i) \cdot O(1)]$$

$$= O\left(\sum_{i=1}^{n} B(i)\right)$$

$$= O\left(\sum_{i=1}^{n} \lfloor \log_2(i) \rfloor\right)$$

$$= O\left(\sum_{i=1}^{n} \log_2(i)\right)$$

$$= O(\log_2(n!))$$

$$= O(\log(n!))$$

$$= O(n \log n) \text{, por Stirling: } \log n! = n \log n - n + O(\log n) = O(n \log n)$$

## Problema 05
```cpp
void algorithm_E(int n) {
    int count = 0; // O(1)
    for (int i = 1; i <= n; ++i) {
        // n iteraciones
        for (int j = 1; j <= i; ++j) {
            // i iteraciones
            if ((i + j) % 2 == 0) {
                // O(1)
                count++; // O(1)
            }
        }
    }
}
```

**Parte 1:**

Cantidad exacta de iteraciones: $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$

**Parte 2:**

La condición se cumple si $(i)$ y $(j)$ son de la misma paridad, además

$j = 1, 2, 3, \ldots, i \rightarrow$ si $i$ es par se cumple $i/2$ veces, si $i$ impar $(i+1)/2$ veces, para simplificar $\lceil i/2 \rceil$

Finalmente como se cuente para un $(i)$ fijo, la suma total sería: $\sum_{i=1}^{n} \lceil i/2 \rceil$

**Parte 4:**

$$T(n) = O(1) + \sum_{i=1}^{n} i \cdot O(1)$$

$$= O\left(\sum_{i=1}^{n} i\right)$$

$$= O\left(\frac{n(n+1)}{2}\right)$$

$$= O(n^2)$$

**Parte 3:**

Es claro que $T(n) = \frac{n(n+1)}{2}$ del apartado anterior

$$= \frac{n^2}{2} + \frac{n}{2} \geq \frac{n^2}{2} = c \cdot n^2, \text{ para } n \geq 1, \text{ donde } c = 1/2$$

Se concluye que $T(n) = \Omega(n^2)$ y así por la parte 4: $T(n) = \Theta(n^2)$

## Problema 06
```cpp
int R(int n) {
    if (n <= 1)
        return 1;
    return R(n / 3) + 1;
}
```

**Parte 1:**

Notar que $R(n) = R(n/3) + 1 \rightarrow$ llamada a $n/3$ + suma constante, por lo tanto:

$T(1) = O(1)$

$T(n) = T(n/3) + O(1)$

entonces $T(n/3^i) = T(n/3^{i+1}) + O(1)$

es decir $T(n/3^i) - T(n/3^{i+1}) = O(1)$, desde $i = 0, 1, 2, \ldots, \text{MAX_Profundidad}$

**Parte 4:**

Para calcular la máxima profundidad notar que si $n/3^i < 1$ entonces se termina el algoritmo, así $\log_3 n < i$, por lo tanto $i_{max} = \lceil \log_3 n \rceil = \text{MAX_Profundidad}$

**Parte 2, 3, 4:**

Considerar $\sum_{i=0}^{\lceil \log_3 n \rceil - 1} [T(n/3^i) - T(n/3^{i+1})] = \sum_{i=0}^{\lceil \log_3 n \rceil - 1} O(1)$, la parte izquierda es una suma telescópica

$$T(n) - T(1) = \lceil \log_3 n \rceil \cdot O(1)$$

$$T(n) = \lceil \log_3 n \rceil \cdot O(1)$$

$$T(n) = O(\lceil \log_3 n \rceil)$$

$$T(n) = O(\log_3 n)$$

$$T(n) = O(\log n)$$

## Problema 07
```cpp
int S(int n) {
    if (n <= 1)                     // O(1)
        return 1;                   // O(1)
    int sum = 0;                    // O(1)
    for (int i = 0; i < n; ++i) {   // n iteraciones : n accesos a S(n/2)
        sum += S(n / 2);            // O(1)
    }
    return sum;
}
```

**Parte 1, 2, 3:**

Notar que $S(n) = n \cdot S(n/2)$ y $S(1) = 1$

$$T(n) = n \cdot T(n/2) + O(1) = n \cdot \left(\frac{n}{2} \cdot T(n/2^2) + O(1)\right) + O(1)$$

$$= n \cdot \frac{n}{2} \cdot T(n/2^2) + n \cdot O(1)$$

$$= n \cdot \frac{n}{2} \cdot \left(\frac{n}{2^2} \cdot T(n/2^3) + O(1)\right)$$

$$= n \cdot \frac{n}{2} \cdot \frac{n}{2^2} \cdot T(n/2^3) + n \cdot \frac{n}{2} \cdot O(1)$$

Notar que $n/2^i \geq 1 \rightarrow \log_2 n \geq i \rightarrow i_{max} = \lfloor \log_2 n \rfloor$

Por inducción fuerte:

$$T(n) = \prod_{i=0}^{\lfloor \log_2 n \rfloor} \frac{n}{2^i} \cdot T(1) + \prod_{i=0}^{\lfloor \log_2 n \rfloor - 1} \frac{n}{2^i} \cdot O(1)$$

Caso $n = 1$: $T(1) = T(1) + O(1)$

Caso $n = k$ suponiendo válido para todo $n < k$

$$T(k) = k \cdot T(k/2) + O(1)$$

$k = k/2^0$, $\log_2(k/2) = \log_2 k - 1$, $\lfloor \log_2(k/2) \rfloor = \lfloor \log_2 k \rfloor - 1$, al multiplicar por $k$ se aumenta un término que es $k/2^0$

$$= k \cdot \prod_{i=0}^{\lfloor \log_2(k/2) \rfloor} \frac{(k/2)}{2^i} \cdot T(1) + k \dot \prod_{i=0}^{\lfloor \log_2(k/2) \rfloor - 1} \frac{(k/2)}{2^i} \cdot O(1) + O(1)$$

$$= k \cdot \prod_{i=0}^{\lfloor \log_2(k/2) \rfloor} \frac{k}{2^{i+1}} \cdot T(1) + k \cdot \prod_{i=0}^{\lfloor \log_2(k/2) \rfloor - 1} \frac{k}{2^{i+1}} \cdot O(1)$$

$$= \prod_{i=0}^{\lfloor \log_2 k \rfloor} \frac{k}{2^i} \cdot T(1) + \prod_{i=0}^{\lfloor \log_2 k \rfloor - 1} \frac{k}{2^i} \cdot O(1)$$

así queda probado

Como $T(1) = O(1)$ y el segundo término de $T(n)$ es menor que el primero, únicamente se usa el término de la izquierda

$$T(n) = \prod_{i=0}^{\lfloor \log_2 n \rfloor} \frac{n}{2^i} \cdot O(1)$$

$$= \frac{n^{\lfloor \log_2 n \rfloor}}{2^{\sum_{i=0}^{\lfloor \log_2 n \rfloor} i}} \cdot O(1)$$

$$= \frac{n^{\lfloor \log_2 n \rfloor}}{2^{\lfloor \log_2 n \rfloor \cdot \frac{\lfloor \log_2 n \rfloor}{2}}} \cdot O(1), \text{ usando } n \sim \lfloor n \rfloor \text{ y } \log_2 n \sim \log n$$

$$= \frac{n^{\log n}}{2^{\frac{\log n \cdot (\log n + 1)}{2}}} \cdot O(1), \text{ como } n = 2^{\log n}$$

$$= \frac{2^{(\log n)^2}}{2^{\frac{\log n \cdot (\log n + 1)}{2}}} \cdot O(1)$$

$$= 2^{(\log n)^2} \cdot O(1)$$

$$= O(2^{(\log n)^2})$$
